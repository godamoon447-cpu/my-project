# FRAME/04 — Google AI Studio 继续开发指南与接力提示词包

> 本文档为 **FRAME/04** 街头奶油原木精品自助拍照亭（Web 端体验版）由 Antigravity 本地开发接力至 **Google AI Studio (`https://aistudio.google.com/apps`)** 继续迭代与在线预览的完整上下文、架构规范与即粘贴提示词包。

---

## 一、仓库与在线地址（Single Source of Truth）

- **GitHub 仓库**：`https://github.com/godamoon447-cpu/my-project.git`
  - 主分支：`main`
  - 静态部署分支：`gh-pages`（同步包含根目录 `index.html`、`v2/index.html`、`v3/index.html`、`demo/frames/*`、`demo/transitions/*`）
  - **提交护栏**：禁止提交 `frames/`（约 60MB 原始大图目录）与 `.vscode/`
- **GitHub Pages 在线预览**：
  - 根目录可用入口（`./demo/` 路径匹配，当前可直接加载最新 V2 `kf0_street.jpg`）：`https://godamoon447-cpu.github.io/my-project/`
  - 子目录目标入口（需先完成 `./demo` → `../demo` 修复后启用，详见仓库 Issue）：`https://godamoon447-cpu.github.io/my-project/v3/`
- **本地主工程参考路径（Antigravity 端）**：
  - 源码：`D:\anti\life4cut-miniprogram\tools\visual-qa.html`
  - 单文件离线版：`D:\anti\FRAME04_体验版_单文件.html`
  - GitHub 同步仓库：`D:\anti\my-project\`（含 `D:\anti\my-project\v3\`）
  - Google Flow 转场素材目录：`D:\anti\life4cut-miniprogram\tools\demo\transitions\`（同步至 `D:\anti\my-project\demo\transitions\`）
  - **第一幕最新 V2 奶油橡木同排亭子源素材**：`D:\anti\flow-mcp-out\FRAME04_CREAM_INLINE_V2\_ref_kf0.jpg`（对应打包后的 `demo/transitions/kf0_street.jpg`，`720×1280` · `147,569 bytes`）
- **当前 `demo/transitions/manifest.json` 关键字段**：
  - `version`: `2026-12-23-cream-inline-v2-kf0-1798017687289`
  - `kf0_street.jpg`: `147569 bytes`
  - `alignment.kf4_dispenser`: `{ slitY: 0.433, trayBottomY: 0.692, lipTopY: 0.642, trayLeft: 0.16, trayRight: 0.16 }`

---

## 二、FRAME/04 产品架构摘要

### 1. 视觉与交互主线（物理自助拍照亭沉浸感）
- **Step 0（第一幕 · 街头欢迎页 `#boothFlowBg` / `kf0_street`）**：
  - **明确素材要求**：点开第一幕（Step 0 欢迎页 `#boothFlowBg` / `kf0_street`）必须替换为最新的 **V2 奶油橡木同排亭子素材**（本地源文件：`D:\anti\flow-mcp-out\FRAME04_CREAM_INLINE_V2\_ref_kf0.jpg`，对应打包后的 `demo/transitions/kf0_street.jpg`），确保第一幕一打开就是最新的**同排建筑街景实拍图**（不可回退旧版暗色或独立亭子素材）。
  - **三端强制同步**：该 V2 第一幕素材与 `#boothFlowBg` / `kf0_street` 引用必须同步更新到 `D:\anti\life4cut-miniprogram\tools\visual-qa.html`、`D:\anti\FRAME04_体验版_单文件.html` 和 `D:\anti\my-project\v3\`（同步覆盖 `demo/transitions/kf0_street.jpg` 与 `manifest.json` 版本号及字节数）。
  - **严格仅有 2 个入口主按钮**：`自己拍`、`邀好友一起拍`。
- **Step 1（亭内 21.5 英寸内嵌哑黑触控屏 · 选框）**：
  - 共 **54 款相框**（`demo/frames/` 中 **31 款真实高清 JPG 相框** + **23 款程序化内置相框**）。
  - 排序规则：**前 25 款为高饱和多彩活力相框优先展示**（如 `CORAL`、`TARTAN`、`AQUA`、`CHERRY`、`LAGOON` 等），紧接复古胶片、丝绒、琥珀玳瑁、拼色等系列。
  - 内联 54 框清单并懒加载轻量 JPG，确保移动端首屏秒开（禁止在 `<head>` 重新引入 `winter-assets.js`、`booth-scenes.js`、`repo-frames.js` 阻塞脚本）。
- **Step 2（仰视顶部柔光条与定焦镜头机位 · 拍摄与选图）**：
  - 支持实景摄像头拍照（含自拍 `⇄ 镜像`、电动镜头高低机位微调 `-1/0/1` 与构图引导）或本地相册上传。
  - 支持 60fps 拖拽平移与缩放裁切、2 步点击 `⇄` 互换相格、照片库暂存（`photoVault`）。
- **Step 3（回落亭内触控屏 · 滤镜、换框与日期戳）**：
  - 支持胶片滤镜切换、`⊘ 原图`、`◉ 按住原图` 实时对比、快捷 `换框` 抽屉（不丢失已拍照片）、`📅` 日期印章开关。
- **Step 4（俯视拉丝银色取片槽 · 真实热升华出片与塑封打卡）**：
  - 通过 `manifest.json` 的 `alignment.kf4_dispenser` 锚点精确对齐出纸缝与倾斜托盘。
  - 热升华三色套印声效 + 用户**真实合成照片条**逐段从暗色出片口吐出，伴随裁刀切纸声落入金属取片托盘（重力回弹）。
  - 点击 `✦ 点击拿起照片` 后提供 3 种高质感导出与预览模式：
    1. **`✨ 塑封打卡`（`exportMode = 'sleeve'`，招牌高光模式）**：
       - **背景**：极简建筑街景浅景深虚化（优先柔和虚化最新 V2 `kf0_street.jpg` + 冷石板灰/暖香槟色光学散景光斑）。
       - **主体**：用户真实合成的四格/多格照片条以 `-2.0°` 自然悬浮于平视视角（**零人手、零手指**），配多层柔和环境光遮蔽阴影。
       - **透明高光 PVC 塑封保护套**：比相纸边缘外扩约 `+2.4%`，带有半透明塑料折射描边、`1.5px` 精细热压内焊缝、顶部居中**半圆抽拉缺口（crescent thumb-notch）**，以及随指针/时间微动的对角高光薄膜反光带与边角光泽；支持实时预览、`#saveSheet` 微信/iOS 长按保存高清 PNG、`navigator.share`、桌面 PNG 下载及 3 秒实况录制。
    2. **`纯净原图`（`clean`）**：像素级无裁切原始高清相纸输出。
    3. **`暗调实景`（`scene`）**：深胡桃木桌面平铺实景呈现。

### 2. Google Flow 9:16 纯第一人称无手 POV 转场系统（`demo/transitions/`）
所有关键帧与转场视频均为 Google Flow 生成的 **`9:16` 纯第一人称使用者视角（零人手、零人脸、零人物倒影、零画面文字）**：
- **4 张核心建筑连贯关键帧（Nano Banana 3）**：
  - `kf0_street.jpg`：**最新 V2 奶油橡木同排亭子**建筑街景实拍图（`147,569 B`），同时作为 Step 0 第一幕 `#boothFlowBg` 开屏主视觉
  - `kf1_monitor.jpg`：进入暗石板灰帘内直视内嵌 21.5 英寸哑黑触控屏
  - `kf2_camera.jpg`：微微仰视顶部柔光灯条与镜头机位
  - `kf4_dispenser.jpg`：俯视下方暗色水平热升华出片口与倾斜金属取片槽
- **4 段 `3s · 720p` 丝滑首尾帧过渡视频（Omni 1.2 Flash）+ 可选倒放片段**：
  - `t01_enter.mp4`、`t12_camera.mp4`、`t23_screen.mp4`、`t34_dispenser.mp4` 及反向片段 `t10_exit.mp4`、`t21_monitor.mp4`、`t43_monitor.mp4`（由 `manifest.json` 声明；离线或单文件环境下优雅回退至 `900ms` 光学关键帧推拉/俯仰转场，零 404 报错）
- **全按钮转场与防卡死机制（`#povTransitionStage`）**：
  - 每一个主按钮及返回/重置按钮（`←`、`街景入口`、`再拍一张`）均触发预加载第一人称 POV 转场。
  - 播放期间右下角显示极简半透明胶囊 `轻触快进 ▸`，轻触画面可将倍速提至 `2.6x`（或末尾 `200ms` 平滑叠化收尾）。
  - 串行零争抢预加载不阻塞 Step 0 首屏，且内置 `3800ms` 安全看门狗防止移动端 WebView 卡死状态锁。

---

## 三、严禁突破的产品红线（Product Redlines）

在 Google AI Studio 中继续开发或重构任何模块时，**必须 100% 遵守以下红线**：

1. **第一幕必须呈现最新 V2 奶油橡木同排亭子实拍图**：Step 0 欢迎页 `#boothFlowBg` / `kf0_street` 必须使用最新 V2 奶油橡木同排亭子素材（`D:\anti\flow-mcp-out\FRAME04_CREAM_INLINE_V2\_ref_kf0.jpg` → 打包后 `kf0_street.jpg`），确保一打开就是最新的同排建筑街景实拍图，并同步更新至 `visual-qa.html`、`FRAME04_体验版_单文件.html` 与 `D:\anti\my-project\v3\`。
2. **ZERO 人手 / 人像 / 演示模特图**：界面、关键帧、转场视频、塑封打卡背景、默认相格占位图中**绝对禁止出现任何手部、手指、衣袖、人脸、剪影或镜头人像倒影**。
3. **ZERO 格数筛选行（No Count-Filter Row）**：Step 1 选框界面禁止出现按格数（如「2格 / 4格 / 6格」）筛选的独立标签行。
4. **ZERO 步骤剧透文案（No Step Spoilers）**：禁止出现 `01 选框`、`02 拍摄`、`第一步`、`Step 1/4` 等打破沉浸感的剧透式步骤编号文案。
5. **严格仅保留 2 个 Step 0 按钮**：入口街景页仅允许 `自己拍` 与 `邀好友一起拍` 两个按钮，不得堆砌多余入口或装饰角标。
6. **ZERO 第三方品牌、门店或地域名称**：全站可见文案、相框命名与代码注释中严禁出现 `Haru`、`Mono`、`Don't Lxxk Up`、`Dazz`、`Kodak`、`Life4Cut`、`Photoism`、`Autofoto`、`PicaPica`、`NOMO`，以及 `首尔`、`韩国`、`韩系`、`明洞`、`弘大`、`圣水` 等字样。
7. **保留全部既有高完成度交互**：54 款相框（25 款高饱和多彩优先）、60fps 拖拽缩放裁切、2 步 `⇄` 换格、Step 3 `换框` 抽屉、`⊘ 原图` / `◉ 按住原图`、`📅` 日期戳、自拍 `⇄ 镜像`、镜头高低机位微调、`#saveSheet` 微信长按保存灯箱。

---

## 四、Google AI Studio 即粘贴继续开发提示词（Ready-to-Paste Prompt）

> 下载仓库根目录当前可用的 `index.html`，上传到 **Google AI Studio Build (`https://aistudio.google.com/apps`)** 并粘贴下方提示词，即可**自动顺带完成阻塞脚本剥离、远程素材基址切换与旧版 WebView `??` 兼容修复**。

```markdown
你正在接力继续开发 **FRAME/04** —— 一款奶油原木精品街头自助拍照亭风格的高质感移动端 Web 应用（仓库：`https://github.com/godamoon447-cpu/my-project.git`，根目录可用预览：`https://godamoon447-cpu.github.io/my-project/`）。

### 导入后先自动执行这 3 项清理与加固（保留其余全部 UI/交互）
1. **移除 `<head>` 中的 3 个阻塞脚本**：删除 `winter-assets.js`、`booth-scenes.js`、`repo-frames.js` 的 `<script src="...">` 标签（约 2.8MB），恢复内联轻量 `window.BOOTH_SCENES = { streetBg: "", interiorBg: "" };`。
2. **锁定远程静态资源基址**：将 `DEMO_BASE`、`REPO_FRAMES_META` 的 `./demo/frames/` 以及 `loadBackgroundAssets()` 的 `./demo/frames/` 默认指向 `https://godamoon447-cpu.github.io/my-project/demo`（确保 AI Studio 沙盒预览零 404 加载全部 54 款相框、最新 V2 `kf0_street.jpg` 与 720p POV 转场视频），并确保生成子目录版（`v2/`、`v3/`）时统一使用 `../demo`。
3. **修复旧版 WebView 语法兼容**：将 `applyManifestAlignment()` 中的 ES2020 `??` 空值合并运算符改为 ES2019 兼容取值函数（`pickDefined`），避免较老微信/Android WebView 解析整个 `<script>` 失败。

### 现有完整实现与硬要求
1. **Step 0 第一幕欢迎页（`#boothFlowBg` / `kf0_street` 硬要求）**：打开即全屏呈现最新 **V2 奶油橡木同排亭子**街景实拍图（`demo/transitions/kf0_street.jpg`，`147,569 B`），严禁回退旧版暗色 SVG/CSS 独立亭子占位层；严格只保留 2 个入口按钮：`自己拍`、`邀好友一起拍`。
2. **Step 1**：哑黑触控屏选框，共 54 款相框（31 款实图 + 23 款内置），前 25 款高饱和多彩活力相框优先排序。
3. **Step 2**：仰视顶部柔光灯条与定焦镜头拍摄/传图，支持自拍 `⇄ 镜像`、电动高低机位微调（高机位/平视/低机位，核验关闭镜像 `.unmirrored` 时方向正常）、60fps 拖拽缩放裁切、2 步 `⇄` 互换相格。
4. **Step 3**：回落触控屏精修（滤镜、`⊘ 原图`、`◉ 按住原图`、快捷 `换框` 抽屉、`📅` 日期印章）。
5. **Step 4**：根据 `manifest.json` 的 `alignment.kf4_dispenser`（`slitY: 0.433, trayBottomY: 0.692, lipTopY: 0.642, trayLeft: 0.16, trayRight: 0.16`）对齐出纸缝与托盘，出片后支持 `✨ 塑封打卡`（虚化最新 V2 `kf0_street.jpg`、完全零人手）、`纯净原图`、`暗调实景` 与 `#saveSheet` 长按保存。
6. **POV 转场系统（`#povTransitionStage`）**：保留 4 张关键帧、720p 正反向转场 MP4、`轻触快进 ▸`（2.6x）、`3800ms` 看门狗及离线光学兜底。

### 不可违背的产品红线
- 第一幕 `#boothFlowBg` / `kf0_street` 必须直接显示最新 V2 奶油橡木同排亭子实拍图。
- 绝对零人手、零人脸、零示例人像；绝对不加格数筛选行；绝对不加步骤剧透编号文案；Step 0 严格仅 2 个按钮；绝对禁止出现任何第三方品牌/店铺/地域词。

### 当前接力目标
完成上述 3 项自动清理并实时渲染 `390×844` 手机端预览壳后，逐项确认：第一幕 V2 街景秒开无旧占位层、Step 2 关闭镜像后切换高/低机位方向正确、Step 4 出纸缝与实景图对齐、全部 54 款相框与转场正常播放，随后等待我的下一轮精修指令。
```

---

## 五、当前待办与已知边界（详见仓库 Issue）

1. **`v2/index.html` 与 `v3/index.html` 路径修复 & 剥离 2.8MB 阻塞脚本**：`d5f44a4` 将 `./demo` 覆盖进了 `v2/` 和 `v3/` 子目录并重新引入 3 个阻塞脚本；在 AI Studio Build 完成上方提示词清理后导回替换根目录 `index.html` 与 `v2/v3`（仅把基址改为 `./demo` / `../demo`）即可一次清零。
2. **双端验证 checklist**：
   - `manifest.json` 已完成 `kf0_street.jpg` 字节数修正（`147569`）与 `alignment.kf4_dispenser` 写入，且 `main` 与 `gh-pages` 同步对齐。
   - 在 `390×844` 实机/模拟器确认 Step 4 出纸缝与 `kf4_dispenser.jpg` 对齐（如需微调直接改 `manifest.json` 的 `alignment.kf4_dispenser` 即可，无需改 HTML）。
   - 核验 Step 2 取消 `⇄ 镜像` 后切换高/低机位视频预览与成片裁切方向一致。
