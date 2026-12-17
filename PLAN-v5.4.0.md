# V5.4.0 功能规划：字幕与视频进度自动校对 + 文件夹自动铺开

> 状态：**已实施（2026-12-17），待复现设备实测验收**（2026-12-17 审阅修订；与初稿的差异见文末「八、审阅修订记录」）
> 范围：仅修改 `PikPak_Enhancement_Master.user.js`（单文件交付，无构建系统），同步版本号与 README。
> 行号基准：当前 main 分支 v5.3.0（82,790 行）。
> 界面文案：全部硬编码中文，不新增 i18n 键、不动语言包。

---

## 一、需求背景

| # | 需求 | 说明 |
|---|------|------|
| 1 | 字幕与视频进度自动校对 | 现状：点击进度条 seek 后字幕不显示。期望：seek 后字幕自动恢复并跟随视频进度；偏移量可通过**字幕时长与视频时长对比**自动校准，并支持手动微调 |
| 2 | 文件夹自动铺开 | 将文件夹中的所有文件（含各级子文件夹内的文件）移动到该文件夹的父目录下，实现「铺平」 |

---

## 二、调研结论

### 2.1 字幕体系现状

- 脚本**自带播放器**：`<video id="pk_video">` 模板（:50525），字幕层 `#pk_sub_render_layer` / 文本节点 `#pk_sub_text`（:50521-50522，z-index 40，`white-space:pre-wrap`）；播放器内 `v` 取于 :50787。
- 字幕方案：**隐藏 TextTrack 存 cue + 自定义 div 渲染**。`createFreshSubtitleTrack()`（:53333）创建 `mode='hidden'` 的 `addTextTrack` 轨道，并把旧的 `pk-subs` 轨道置 `disabled`、清 `oncuechange`。
- 字幕状态 `subState`（:53323）：`{ hasSub, size, pos, offset, bgOpacity, track, blobUrl }`。
- **四条挂载路径代码重复四份**：

  | # | 路径 | 位置 |
  |---|------|------|
  | 1 | 本地导入 / 拖拽 `processSubtitleFile` | :53356-53434 |
  | 2 | 云盘同名字幕 `autoMatchCloudSubtitle` | :53565-53694 |
  | 3 | 在线字幕（迅雷 / SubtitleCat）`mountSubtitleText` | :53950-54011 |
  | 4 | 云盘手动选字幕 | :54344-54425 |

- 解析：SRT/ASS → VTT 文本（`convertSrtToVtt` :53523 / `convertAssToVtt` :53489）→ 行级正则二次解析为**秒制浮点**时间并 `addCue(new VTTCue(...))`。路径 3 的中间形态是 `[startSec, endSec, text]` 三元组数组（:53954-53974），且解析更严格（丢弃 `end ≤ start`、逐行去标签）。
- 渲染写法不一致：路径 1/2/4 用 `innerHTML`（去标签 + `\n`→`<br>`），路径 3 用 `textContent`。
- `blobUrl`：路径 1/2/4 都会生成 VTT Blob，但**从未用于挂载**，属死代码（仅 `softSwitch` :49555-49558 做 revoke）。

### 2.2 「seek 后字幕不显示」的触发条件（初稿结论已被推翻）

初稿认定「对同一 `<video>` 重赋 `src` 会清空其全部 TextTrack」。**实测不成立**（2026-12-17，Chrome 159 无头模式，`addTextTrack` 轨道 + 2 条 cue，seek 到 cue 内）：

| 重载方式 | 对应脚本路径 | 重载后轨道 | cue 数 | `activeCues` | `cuechange` |
|----------|--------------|-----------|--------|--------------|-------------|
| `v.src = url` | 普通直链 | 仍是同一对象，`hidden` | 2 | 正确 | 触发 |
| `removeAttribute('src')+load()+src+load()` | 原画直链（:50256-50263） | 同上 | 2 | 正确 | 触发 |
| `src=""+load()` | `softSwitch`（:49565） | 同上 | 2 | 正确 | 触发 |
| MSE blob URL 重挂 | hls.js `detachMedia`/`attachMedia` | 同上 | 2 | 正确 | 触发 |

代码复核：脚本内除 `softSwitch`（:49555-49560）外，没有任何地方重置或禁用字幕轨；四份渲染器每次都重新查询 `#pk_sub_text`，不持有 DOM 引用。

**结论**：会重载 `src` 的路径（错误回滚 :51686 / :51710 / :51734、画质切换 :53297、看门狗 :50062、音频兜底 :50376）**在 Chromium 上不是**字幕消失的原因；用户设备上的真实触发条件尚未定位（Safari / Firefox 未测）。因此初稿方案「`loadedmetadata` 时检测到轨道丢失才重挂」在 Chrome 上永远不会触发，不能作为修复手段。

**对方案的影响**：修复不再建立在「某事件后轨道会丢」的假设上，改为**不依赖 TextTrack 生命周期、可自检的渲染**（见 3.1 ②）。是否修复以用户设备上的复现验收为准。

### 2.3 已有偏移功能现状

- `adjustOffset(delta)`（:54645-54657）：面板 ±0.5s 按钮（`#pk_sub_time_dec/inc`）+ 双击 `#pk_sub_time_val` 精确输入（`makeEditable` :54858，绑定 :54898）。实现是直接修改现有 cue 的起止时间。
- 仅内存态，**不持久化**；在线路径挂载时把 offset 归零（:54000/:54008），本地/云盘路径不归零——但新 cue 是按原始时间建的，结果是**显示值与实际偏移不一致**（遗留问题，顺带修正）。
- 暂停时调整偏移不会立即重渲染。
- **没有任何自动校准逻辑**。

### 2.4 自动校准的数据依据

- 迅雷接口的 `duration`(ms) 是「字幕对应视频的时长」，同一番号不同版本各不相同（如 SSIS-001：8815s / 8880s / 8825s / 8918s）。
- 抽样 6 条字幕：「最后一条 cue 结束时间」与 `duration` 完全重合的有 5 条（语音转写字幕，片尾无留白），首条 cue 均在开头 10 秒内；另有 1 条声明 8918s、末句在 8824.7s（片头对齐、片尾多 93s 无台词）。
- 含义：对语音转写字幕，「末句对齐片尾」基本成立；对人工制作的电影/剧集字幕，末句早于片尾几十秒是常态，按此校准会**把本来同步的字幕推后**。算法必须带保护（见 3.1 ③）。

### 2.5 文件夹操作现有基础设施（全部可复用）

| 能力 | 实现 | 位置 | 备注 |
|------|------|------|------|
| 移动引擎 | `executeFileTransfer(items, opType, sourcePid, targetPid, targetNameForLog)` | :43579 | 500 分块、FloatBar、movingIds 锁、跨 tab 同步、缓存 patch；`'root'`→`''`（:43651）。**无返回值，失败在内部 Toast 并吞掉**（:43824） |
| 递归扫描 | `coreRecursiveEngine(roots, { signal, onFile, onFolder, onProgress, preferFresh })` | :11070 | BFS、自适应并发、重试；`onFile(file, folder)`；终止性错误抛出，返回 `stats`（含 `failedFolders`） |
| 删除 | `executeBatchDelete(ids, { hardDelete, explicitItems, silent })` | :65709 | UI 感知（锁、缓存、跨 tab、删除校验）；`hardDelete:false` 即移入回收站（:65848） |
| 确认 / 提示 | `showConfirm(msg, title, options)` :20496（Promise，文案经 `esc` 转义）、`showToast` :20764、`FloatBarManager.create()` :14974 | — | — |
| 右键菜单 | 模板 `#pk-ctx` :15653-15690（静态项 `#ctx-prune` :15673）；`itms` 映射 :42527-42548；普通模式分支 :42900-42985（`hasFolder` 显示 prune :42971-42973）；点击绑定 :79499-79530 | — | 桌面与移动端**共用同一个菜单**，如 `#ctx-prune` :79513 |
| 视图与目标 | `getOperationTargetIds()` :14869 取操作目标；`captureManagerViewContext()` :65613 一次取齐全部特殊模式标记；当前目录 `S.path[S.path.length-1].id` | — | — |
| 参照实现 | `UI.btnPrune.onclick`（清理空文件夹） | :63215 | 流程结构照此编写 |

**结论：没有现成的「文件夹铺开」功能，但执行链可全部复用。**

---

## 三、方案设计

### 3.1 改动一：字幕与视频进度自动校对

改动全部位于播放器段（约 :49545–54910）。

**① 统一字幕数据源与挂载**

- `subState` 改为 `{ hasSub, size, pos, bgOpacity, track, rawCues, name, autoOffset, manualOffset }`：`rawCues` 为按开始时间排序的 `[start, end, text]` 数组（未经偏移的原始时间轴）。移除 `blobUrl`、三处 Blob 生成及 `softSwitch` 的 revoke。
- 新增 `parseSubtitleCues(vttText)`：收敛四份行级解析，统一采用路径 3 的严格规则（丢弃 `end ≤ start` 的 cue；逐行去 `<标签>`，去后为空的行丢弃）。
- 新增 `mountSubtitleCues()`：`createFreshSubtitleTrack()` → 按「原始时间 + autoOffset + manualOffset」逐条 `addCue` → 注册唯一的 `oncuechange` → 同步面板（名称、开关、偏移显示）→ `updateSubStyle()`。
- 新增 `showSubtitleText(text)`：统一用 `textContent` 写入并切换 `display`（模板已有 `pre-wrap`，换行天然保留；不再使用 `innerHTML`）。
- 四条路径统一改为：取文本 → `parseSubtitleCues` → `subState.rawCues / name` 赋值 → `mountSubtitleCues()`。每条路径挂载**新字幕**时 `manualOffset = 0`、`autoOffset` 重新计算。

**② 自检式字幕跟随（核心）**

- 新增 `syncSubtitleToVideo()`，在 `loadedmetadata`、`seeked`、`playing`、`timeupdate` 上调用：
  1. `rawCues` 为空 → 返回；
  2. 轨道失效（不在 `v.textTracks` 中 / `mode !== 'hidden'` / cue 数与 `rawCues` 不一致）→ `mountSubtitleCues()` 重挂（限 1 次/秒，防止异常循环），并 `console.warn('[SubSync] …')` 记录一次现场；
  3. 按 `v.currentTime − autoOffset − manualOffset` 在 `rawCues` 中二分查找当前应显示的 cue，与已显示文本不一致则 `showSubtitleText()`。
- `cuechange` 仍是主路径（帧级精度）；`syncSubtitleToVideo()` 是兜底——任何 seek / 重载后 ≤250ms 内字幕与画面对齐，不依赖各浏览器对 TextTrack 的处理差异。
- `softSwitch` 重置处（:49559-49560）同步清空 `rawCues / autoOffset / manualOffset`，保持「切集重新匹配」的现有语义。

**③ 偏移量自动校对（字幕时长 vs 视频时长）**

- 时机：每次 `mountSubtitleCues()` 后、视频时长可用时计算一次（`loadedmetadata` / `durationchange`）；同一次播放内的重挂沿用已算好的值，不重算、不覆盖手动微调。
- 算法：`autoOffset = v.duration − subEnd`（`subEnd` = 最后一条 cue 的结束时间，即「片尾对齐」）。
- **保护条件**（全部满足才应用，否则保持 0）：视频时长有效且 > 0；`0.5s ≤ |autoOffset| ≤ min(90s, v.duration × 10%)`（死区避免无意义微移，相对上限避免短片被大幅平移）；该「视频 + 字幕」组合在本页面会话内未被撤销过（内存 Set，不落盘）。
- 应用后提示：「已按视频时长自动校对字幕：+65.0s（点此撤销）」。为 `showPlayerNotice`（:54029）增加可选 `onClick` 参数：可点击的提示 `pointer-events:auto`、停留 8s；点击 → `autoOffset = 0`、重挂、记入撤销 Set。
- 人工字幕可能误校（见 2.4），因此提供撤销；手动微调在自动值基础上叠加。

**④ 手动微调**

- `adjustOffset(delta)` 改为：`manualOffset += delta` → `mountSubtitleCues()` → `syncSubtitleToVideo()`，暂停状态下也立即生效。
- `#pk_sub_time_val` 显示合成值 `autoOffset + manualOffset`；双击精确输入设置的是合成值：`manualOffset = 输入 − autoOffset`。复用现有面板控件，不新增 UI。

**⑤ 存储：不新增任何持久化**

自动校准每次挂载时现算，手动微调与撤销记录仅内存态；不新增配置项、不新增存储键。

### 3.2 改动二：文件夹自动铺开

**入口**

- 右键菜单：`#pk-ctx` 模板在 `#ctx-prune`（:15673）后新增静态项 `#ctx-flatten`「文件夹铺开」；`itms` 增加 `flatten`；普通模式分支（:42971 附近）在「选中项恰为 1 个文件夹」时显示。
- 显示条件：`kind === 'drive#folder'`、非系统项（`!isSystemItem`）、且为普通目录视图——复用 `captureManagerViewContext()`，要求回收站 / 分享 / 分享解析 / 收藏 / 最近 / 历史 / 离线 / 上传 / 透视 / 查重 / 分析模式全部为 false，且当前目录为真实目录（`isRealHomeFolderId`）。
- 点击：在 :79513 同一块直接绑定 `onclick`，经 `getOperationTargetIds()` 取目标后调用 `flattenFolder()`。桌面与移动端共用该菜单，一处绑定覆盖两端；**不新增工具栏按钮**。

**执行流程**（新函数 `flattenFolder(folderItem)`，结构参照 :63215）

1. 解析父目录：`parentPid = S.path[S.path.length-1].id || 'root'`；目标文件夹被其它操作占用（`isPathBusy`）→ 提示稍后再试。
2. 递归扫描：`coreRecursiveEngine([{ id, name }], { preferFresh: true, signal, onFile })` 收集全部文件并统计子文件夹数，FloatBar 显示「正在扫描…」。抛错或 `stats.failedFolders > 0` → Toast 报错终止，不做任何移动。
3. `showConfirm` 确认：
   - 有文件：「将 N 个文件从『Y』及其 M 个子文件夹移动到上级目录『X』。完成后若『Y』内已无文件，将连同空子文件夹移入回收站。上级目录已有同名文件将被跳过。」
   - 无文件：「『Y』内没有文件，是否将其及 M 个空子文件夹移入回收站？」
4. 重名预检：`apiList(parentPid)` 取父目录现有条目；与父目录现有条目同名（文件或文件夹）、以及扫描集内部互相同名（保留首个）的文件 → 记入跳过集。
5. 移动：`executeFileTransfer(toMove, 'move', folderItem.id, parentPid, parentName)`，自动获得 500 分块、进度浮条、移动锁、缓存同步。
6. **复扫源文件夹**（`preferFresh: true`）：仅当已无任何文件时，`executeBatchDelete([folderItem.id], { hardDelete: false, explicitItems: [folderItem] })` 将其整棵移入回收站；仍有文件则保留文件夹。
7. 汇总 `showToast`：有跳过或残留时提示「已移动 N 个，跳过重名 M 个（列前 3 个文件名），K 个文件仍在原文件夹内」；全部顺利时不重复提示（`executeFileTransfer` 自带成功 Toast）。

**边界情况**

| 场景 | 处理 |
|------|------|
| 父目录为根目录 | `parentPid = 'root'`，`executeFileTransfer` 内部转 `''`（:43651） |
| 有重名 / 部分移动失败 | 对应文件留在原子文件夹内，**源文件夹保留**不入回收站 |
| 文件夹内没有文件（只有空子文件夹） | 确认后直接整棵移入回收站 |
| 回收站、收藏、最近、搜索、透视等特殊视图 | 入口不显示 |
| 扫描失败 / 中断 | 不做任何移动 |
| 目标文件夹正被其它操作占用 | 提示稍后再试 |

---

## 四、版本与文档（fork 分发要求）

- 版本 5.3.0 → **5.4.0**，三处同步：
  - `PikPak_Enhancement_Master.user.js:11` `@version`
  - `PikPak_Enhancement_Master.meta.js:11` `@version`
  - `version.json`（`version` 与 `updatedAt`）
- `README.md`：
  - 「批量与空间管理」小节新增「文件夹铺开」条目（:92「智能整理」之后）；
  - 「媒体播放增强 > 字幕系统」（:146）补充：seek 后字幕自动对齐、按视频时长自动校准偏移（可撤销）；
  - 「更新日志」新增 V5.4.0 条目（:325 之前）。

## 五、改动清单

| 文件 | 位置 | 内容 |
|------|------|------|
| user.js | :11 | @version 5.4.0 |
| user.js | :49555-49560（softSwitch） | 移除 blobUrl revoke；重置时清空 `rawCues / autoOffset / manualOffset` |
| user.js | :53323（subState） | 新增 `rawCues / name / autoOffset / manualOffset`，移除 `blobUrl` |
| user.js | :53356 / :53565 / :53950 / :54344（四条挂载路径） | 收敛为「取文本 → parseSubtitleCues → rawCues → mountSubtitleCues()」 |
| user.js | :54029（showPlayerNotice） | 增加可选 `onClick`（可撤销的校准提示） |
| user.js | :54645（adjustOffset） | 改为重挂式更新 + 合成值显示 |
| user.js | :54601-54616 之后（字幕面板绑定段） | 新增 `parseSubtitleCues` / `mountSubtitleCues` / `showSubtitleText` / `syncSubtitleToVideo`，自动校准，四个事件监听 |
| user.js | :15673（#pk-ctx 模板）、:42527（itms）、:42971（普通分支）、:79513（点击绑定） | 「文件夹铺开」菜单项 |
| user.js | 新增函数（:63215 附近） | `flattenFolder()` |
| meta.js | :11 | @version 5.4.0 |
| version.json | :2-3 | 5.4.0 + updatedAt |
| README.md | :92 / :146 / :325 三处 | 功能说明 + 更新日志 |

## 六、验证

1. `node --check PikPak_Enhancement_Master.user.js` 语法校验。
2. 字幕（需 PikPak 登录，在**复现过问题的设备**上实测）：
   - 带字幕视频 → 拖进度条到未缓冲区（触发 403/416 回滚）→ 字幕自动恢复并对齐新进度；若仍不显示，控制台应有 `[SubSync]` 日志，据此继续定位；
   - 暂停状态点击进度条 → 字幕立即切换到对应台词；
   - 切换画质 → 字幕不丢；切集 → 重新正常匹配（现有语义不变）；
   - 用迅雷字幕（末句贴片尾）验证自动校准：偏移在保护范围内 → 自动应用并出提示，点提示可撤销；人为制造 > 90s 或 > 10% 的偏差 → 不校；±0.5s 微调在自动值上叠加、立即生效；
   - 本地导入含 `<` `>` 字符的字幕 → 按纯文本显示，换行正常。
3. 文件夹铺开：
   - 右键文件夹「文件夹铺开」→ 确认信息正确 → 执行后文件都在父目录、源文件夹入回收站；
   - 父目录预置同名文件 → 跳过、源文件夹保留、汇总提示；多级子文件夹 → 全部提升到父目录；空文件夹 → 直接入回收站；
   - 顶层文件夹（父目录为根）→ 正常执行；回收站 / 收藏 / 透视视图 → 菜单项不出现；移动端长按菜单 → 可用。

## 七、默认决策

| 决策点 | 采用默认 |
|--------|----------|
| 铺开后源文件夹处理 | 复扫确认已无文件后整棵移入**回收站**（可恢复）；有残留则保留 |
| 重名冲突 | 跳过并汇总提示（不自动重命名、不覆盖） |
| 自动校准算法 | 片尾对齐；保护条件：死区 0.5s、上限 min(90s, 时长×10%)、可撤销 |
| 偏移持久化 | **不做**（自动校准现算，手动微调仅内存态） |
| 入口形式 | 右键 / 长按菜单单项，桌面与移动端共用；不加工具栏按钮 |
| 字幕跟随的实现 | TextTrack 为主 + `timeupdate` 等事件自检兜底，不依赖浏览器轨道行为 |

**需你留意的两点**

- **自动校准采用「自动应用 + 可撤销」**：对语音转写字幕准确，对人工字幕（片尾留白）可能误校，需点一次提示撤销。若更倾向保守，可改为只提示不自动应用——实施前说一声即可。
- **字幕消失的真实触发条件未定位**：Chromium 上已排除重载致轨道丢失。验收以你复现过问题的设备为准；告知浏览器 / 设备型号有助于定向复现。

## 八、审阅修订记录（2026-12-17）

| 项 | 初稿 | 定稿 | 依据 |
|----|------|------|------|
| 字幕消失根因 | 重赋 `src` 清空 TextTrack | Chromium 上不成立；触发条件未定位 | 2.2 实验 |
| 字幕恢复手段 | `loadedmetadata` 时检测轨道丢失才重挂 | 自检式跟随（轨道失效则重挂 + 按时间轴直接渲染） | 同上 |
| 自动校准 | 片尾对齐，阈值 ±90s，仅提示 | 增加死区、相对上限、可撤销 | 2.4 抽样：人工字幕片尾留白会误校 |
| 偏移归零 | 在线路径归零 | 每次挂载新字幕归零 | 2.3 显示值与实际不一致 |
| `blobUrl` | 保留做清理 | 移除 | 2.1 死代码 |
| 铺开后回收文件夹 | 移动后直接整棵入回收站 | 复扫确认无文件后才入；有残留则保留 | `executeFileTransfer` 无返回值且吞错 |
| 入回收站方式 | 直接调 `files:batchTrash` | `executeBatchDelete`（UI 感知） | 2.5 |
| 菜单入口 | 动态插入 + 移动端工具栏派发 | 模板静态项，一处直接绑定覆盖两端 | 2.5 桌面/移动端共用菜单 |
| 行号 | `@version` :13、双击输入 :54885、`showConfirm` :20503 | :11、:54898、:20496 | 代码核对 |
