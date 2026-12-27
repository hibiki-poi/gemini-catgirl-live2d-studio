# Gemini Catgirl Live2D Studio · 基米奈猫娘

**开源 122 层 WebGL2 Live2D 皮套与本地面捕工作台** · Open-Source 122-Layer WebGL2 Live2D Rig & Local Face-Tracking Studio

[![Version](https://img.shields.io/badge/Release-v9.0-6366f1?style=flat-square)](./rig.json)
[![WebGL2](https://img.shields.io/badge/Engine-WebGL2%20%2B%2038--Bone%20LBS%20Physics-7c3aed?style=flat-square)](./index.html)
[![Layers](https://img.shields.io/badge/RGBA%20Layers-122-ec4899?style=flat-square)](#拆件与结构--rig-breakdown)
[![Expressions](https://img.shields.io/badge/Expressions-19-3b82f6?style=flat-square)](#表情换装与动作--expressions-outfits--motions)
[![Outfits](https://img.shields.io/badge/Outfits-6-f43f5e?style=flat-square)](#表情换装与动作--expressions-outfits--motions)
[![Motions](https://img.shields.io/badge/Motions-12-10b981?style=flat-square)](#表情换装与动作--expressions-outfits--motions)
[![License](https://img.shields.io/badge/License-MIT%20%2F%20CC%20BY--NC--SA%204.0-f59e0b?style=flat-square)](./LICENSE)

> **中文简介**：给 Gemini 社区猫娘手搓的一整套 **v9.0 122 层 2D 骨骼物理皮套工程 + 纯前端 WebGL2 交互演播室**。所有图层均独立拆为透明底 RGBA PNG，不依赖 Cubism 编辑器，打开 `index.html` 就能直接在浏览器里玩转 **19 套表情、6 套一键换装（含 Claude / GPT / DeepSeek 社区 AI 娘联动服饰）、12 组动作、WebGL2 模板眼白防漏瞳裁剪**，还自带纯本地 **MediaPipe 摄像头面捕** 与绿幕录屏 ฅ( ̳• ·̫ • ̳ฅ)
>
> **English Intro**: A standalone **v9.0 122-layer 2D skeletal-physics rig & pure-browser WebGL2 studio** built for the Gemini community catgirl. No Cubism editor required—just open `index.html` in your browser for **19 expressions, 6 switchable outfits (including Claude / GPT / DeepSeek AI-chan crossovers), 12 keyframe motions, GPU stencil-buffer sclera clipping, synced eyelash blinking, smooth vowel lip-sync**, and zero-install **local MediaPipe webcam face tracking**!

---

## ✨ v9.0 核心更新 / What's New in v9.0

- **Zipzi 2D 风格 2D 骨骼物理引擎 + 线性蒙皮（LBS）**：参考开源项目 [getzipzi/zipzi-2d](https://github.com/getzipzi/zipzi-2d)，新增 **38 根层级 2D 骨骼**（12 根核心 FK 骨骼 + 26 根多段物理链骨骼，覆盖后发、侧发、刘海、呆毛、猫耳、尾巴、蝴蝶结与裙摆共 13 条物理链），实时模拟父级惯性、重力矩与相位延迟风浪。
- **实时骨骼树可视化与 Spine 4.2 JSON 导出**：按 `B` 键或点击顶栏「🦴 骨骼」可叠加显示青色 FK 骨骼与品红-琥珀色物理链；侧边栏支持一键导出兼容 Zipzi 2D / Spine 4.2 的 `spine_skeleton.json`（含 38 骨骼、122 插槽与 26 组物理约束）。
- **摄像头「🎭 自动表情」面捕**：在本地 MediaPipe 52 项 ARKit Blendshape 基础上新增防抖自动表情切换（鼓嘴→`鼓嘴猫`、皱眉张嘴→`奶凶哈气`、睁大眼张嘴→`惊讶`、单眼眨→`Wink`、微笑→`开心`等），保留 `1`–`8` 快捷键随时手动覆盖。

### 历史更新 · v8.0

- **GPU 眼白模板裁剪 + 睫毛同步眨眼**：WebGL2 启用 `STENCIL_TEST` 实时裁剪粉金异色瞳，按母图精确重切 `eye_R/L_open`、`eye_R/L_lash` 与 `eye_R/L_sclera_mask`，大角度眼动与面捕都不再漏瞳或出现眼周白边。
- **6 套一键换装 + 侧发去残衣 & 动态物理**：新增星夜女仆、慵懒卫衣、Claude 学院、GPT 赛博、DeepSeek 水手 5 套换装，清除侧发残留的 4,444 像素原皮暗色碎布，并为全套换装补齐呼吸起伏与裙摆物理。
- **19 套表情 + 顺滑元音口型**：新增钱眼、无语黑线、星星眼祈求、鼓嘴猫和 3 套萌系哈基米表情（奶凶哈气、委屈老吴、嚼嚼内个），修正全部 11 张嘴型层级（`zIndex <= 57`）与口型拉伸曲线。

---

## 🎬 动作实机预览 / Live Motion Previews

| 挥手打招呼 · 独立手腕<br>Greet & Wave | 喵喵招财猫爪卖萌<br>Cat-Paw Nyan | 星芒星核魔法施放<br>Star Magic Cast |
| :---: | :---: | :---: |
| ![Greet Wave](./demo_greet_wave.gif) | ![Cat Paw](./demo_cat_paw.gif) | ![Star Magic](./demo_star_magic.gif) |

---

## 🧩 122 层透明底拆件与骨骼架构 / 122-Layer Decomposition & Rig

![122-Layer RGBA Decomposition & Rig](./preview_layers_exploded.png)

## 🎭 表情拆分总览 / Expressions Showcase

![Expressions Showcase](./preview_expressions_grid.png)

---

## 🎮 能玩到什么 / What's Inside

- **📷 浏览器本地摄像头实时面捕 / Built-in Webcam Face Tracking (MediaPipe)**
  - 点击顶部 `📷 面捕` 即可直接调用电脑摄像头，纯前端本地运算（视频画面不上传任何服务器），实时追踪转头（X/Y/Z）、单双眨眼、眼球视线、张嘴口型同步、挑眉和微笑猫耳抖动，附带画中画预览与 `🎯 校准中心` 按钮。
  - Click `📷 面捕` in the top bar for zero-install webcam face tracking powered by MediaPipe FaceLandmarker (100% local in-browser inference; no video is uploaded).
- **真·拆件全身可动（122 层透明 RGBA） / 122 Independent Transparent RGBA Layers**
  - 三段后发、猫尾、星空衣摆缎带、独立左右腿（髋+膝联动）、独立褶裙、上半身躯干、前发刘海（带动态投影）、双猫耳、呆毛、粉金异色瞳（含独立眼白裁剪遮罩与前景睫毛）、5 套眉形、4 档元音口型及多套独立手臂与手腕。
- **6 套一键换装（含社区 AI 娘联动） / 6 Switchable Outfits**
  - 星光原皮 (`starlight`)、星夜女仆 (`maid`)、慵懒卫衣 (`hoodie`)、Claude 暖橘学院 (`claude`)、GPT 翠绿赛博 (`gpt`)、DeepSeek 深蓝水手 (`deepseek`)，全部接入呼吸起伏与裙摆延迟物理。
- **7 种手臂手势 + 3 件配饰自由开关 / 7 Smooth-Blended Arm Poses & 3 Props**
  - 支持 `自然`、`挥手`、`比耶`、`双举`、`比心`、`招财猫爪`、`星芒魔法（带悬浮星核）`，外加一键开关悬浮「💫 星环（Halo）」与「🕶️ 星芒半框眼镜（Glasses）」。
- **二阶弹簧阻尼物理 + PV 连播 / 2nd-Order Spring Physics & PV Showcase**
  - 动作、鼠标跟随与摄像头面捕统一走二阶临界阻尼弹簧，支持时间轴拖拽、倍速、BPM 踩点律动、一键 `🎬 PV连播` 以及星云 / 暮紫 / 绿幕 / 透明背景和 WebM / PNG 导出。

---

## 🎭 表情、换装与动作 / Expressions, Outfits & Motions

| 分类 / Category | 数量 / Count | 内容 / List |
| :--- | :---: | :--- |
| **表情 / Expressions** | 19 | 12 套基础表情（默认、开心、俏皮猫嘴、星芒惊喜、心动爱心、调皮吐舌、害羞傲娇、软萌困倦、得意坏笑、委屈泪眼、鼓腮气呼呼、晕头转向）+ 4 套整活表情（钱眼、无语黑线、星星眼祈求、鼓嘴猫）+ 3 套萌系哈基米（奶凶哈气、委屈老吴、嚼嚼内个） |
| **换装 / Outfits** | 6 | 星光原皮 (`starlight`)、星夜女仆 (`maid`)、慵懒卫衣 (`hoodie`)、Claude 学院 (`claude`)、GPT 赛博 (`gpt`)、DeepSeek 水手 (`deepseek`) |
| **手势 / Poses** | 7 | 自然 (Default)、挥手 (Wave)、比耶 (Peace)、双举 (Hands Up)、比心 (Heart)、招财猫爪 (Cat Paw)、星芒魔法 (Star Magic) |
| **动作 / Motions** | 12 | 星云待机呼吸、轻快踏步卖萌、星光摇摆舞步、挥手打招呼、心动爱心歪头杀、调皮吐舌比耶卖萌、星芒灵感大爆发、傲娇哼唧跺脚别过头、喵喵招财猫爪卖萌、星芒星核魔法施放、晕乎乎踉跄稳住、打哈欠软萌犯困 |
| **道具 / Props** | 3 | 悬浮星环 (`prop_halo`)、星芒眼镜 (`prop_glasses`)、悬浮星核 (`prop_star_orb`) |

---

## 📖 使用与直播实战教程 / User & Livestreaming Guide

### 1. 新手 1 分钟上手（零安装直接玩）/ 1-Minute Quick Start
1. **获取文件**：在 [Releases 页面](https://github.com/hibiki-poi/gemini-catgirl-live2d-studio/releases) 下载最新压缩包并解压（或直接访问已开启的 GitHub Pages 链接）。
2. **直接打开**：用 **Chrome / Edge** 打开 `index.html` 即可开始互动，无需安装 Live2D Cubism 或配置任何后端。
3. **基础操控**：
   - **调整机位**：在舞台上**鼠标左键拖拽**移动位置、**滚轮缩放**大小（半身口播机位放大到肩部以上即可）；按键盘 **`0`** 一键居中复位，按 **`R`** 重置全部参数。
   - **切表情与换装**：在右侧面板点击切换 **19 套表情**、**6 套一键换装**（星光原皮 / 星夜女仆 / 慵懒卫衣 / Claude 学院 / GPT 赛博 / DeepSeek 水手）与 **7 种手势**；按键盘 **`1`–`8`** 可直接盲切前 8 套常用表情。
   - **开/关细节**：顶栏可随时开关 **`👁 跟随`**（眼神与头部追随鼠标）、**`🌓 投影`**（刘海动态投影）、**`✨ 特效`**（情绪粒子）、**`💫 星环`**、**`🕶️ 眼镜`**；点击右上角 **`面板`** 可一键隐藏/展开侧边栏。

---

### 2. 开启本地摄像头面捕与麦克风口型 / Local Webcam Tracking & Mic Lip-Sync
> **隐私说明**：面捕基于 MediaPipe `FaceLandmarker` 在浏览器本地实时运算，**摄像头画面和麦克风声音均不会上传到任何服务器**。

1. **确保本地权限可用**：直接双击 `file://` 打开时，部分浏览器会限制调用摄像头/麦克风。若遇到无法授权，在解压目录打开终端跑一行本地静态服务即可解决：
   ```bash
   python -m http.server 8080
   # 然后用 Chrome / Edge 访问：http://localhost:8080/index.html
   ```
2. **开启面捕**：点击顶栏 **`📷 面捕`** 并允许摄像头权限；待左上角画中画出现画面后，**保持自然正脸面对镜头**，点击 **`🎯 校准中心`** 完成零点标定。
3. **实时驱动效果**：转头（X/Y/Z）、单双眨眼、眼球视线（已启用 WebGL2 GPU 模板眼白防漏瞳裁剪）、张嘴 4 档元音口型、挑眉与微笑猫耳抖动都会实时同步。
4. **不开摄像头（纯语音口播/电台模式）**：点击面板里的 **`🎤 麦克风`** 授权麦，说话时自动驱动口型同步，搭配默认开启的 **`自动眨眼`**、**`呼吸待机`** 与 **`👁 跟随`** 即可轻松出镜。

---

### 3. 直播实战：OBS 推流与录屏配置（B站 / 抖音 / Twitch / YouTube 通用）/ OBS Livestreaming Setup

#### 方案 A：窗口采集 + 绿幕抠像（最推荐，支持实时摄像头面捕与随时切表情）
1. 用 Chrome / Edge 单独开一个窗口打开 `http://localhost:8080/index.html`（或线上 Pages 链接），按上面第 2 步开启 **`📷 面捕`** 或 **`🎤 麦克风`** 并调整好半身/全身构图。
2. 在右侧面板将舞台背景切换为 **绿幕**，然后点击右上角 **`面板`** 隐藏全部 UI，只保留纯净绿幕皮套画面。
3. 打开 **OBS Studio** → 来源栏点击 **`+`** → 选择 **窗口采集（Window Capture）** → 选中这个浏览器窗口。
4. 在 OBS 预览区按住 **`Alt`** 拖动红框边缘，裁掉浏览器顶部的标签栏和地址栏，把皮套拖到画面右下角或左下角。
5. 右键该窗口采集来源 → **滤镜（Filters）** → 效果滤镜点 **`+`** 添加 **色度键（Chroma Key）**：
   - 关键颜色类型选 **绿色（Green）**；
   - 推荐微调参数：相似度 `380–420`、平滑度 `60–90`、关键颜色溢出减少 `80–100`（直到绿边完全消失且不吃掉头发/衣服边缘）。
6. **直播中互动技巧**：切回皮套窗口按 **`1`–`8`** 即可瞬间切表情，展开 `面板` 可一键换装（如整活切 Claude / GPT / DeepSeek 皮肤）、切招财猫爪/比心/星芒魔法手势，或开 **`🎵 节拍律动`** + **`Tap 测速`** 跟着直播间 BGM 一起摇摆。

#### 方案 B：OBS 浏览器源 + 透明背景（免绿幕抠像，适合挂机展示 / 纯口播）
1. 在 **OBS Studio** 来源栏点击 **`+`** → 选择 **浏览器（Browser）**。
2. 勾选 **本地文件** 选中 `index.html`（或直接填写 GitHub Pages 网址），宽度建议 `1080`、高度 `1280`（或按你的画布比例调整）。
3. 右键该浏览器源 → 点击 **交互（Interact）**，在弹出的操作窗口里将背景切换为 **透明**，按需点选 **`🎬 PV连播`** 或调整姿势，最后点击右上角 **`面板`** 收起侧边栏即可直接透明叠在直播画面上。

#### 直播防坑小贴士 / Pro Tips for Streamers
- **不要最小化皮套浏览器窗口**：Windows/macOS 下最小化浏览器会触发 Chromium 后台降频导致面捕掉帧；请把皮套窗口放在副屏，或保持非最小化状态留在桌面角落（被游戏窗口挡住也没关系，OBS 窗口采集选 `Windows 10/11 (1903 及以上)` 采集模式即可正常捕获）。
- **开启浏览器硬件加速**：确保 Chrome/Edge 设置中的「使用图形加速」处于开启状态，122 层 WebGL2 渲染 + GPU 眼白裁剪可稳定 60fps 且 CPU 占用极低。
- **中途歪头一键复位**：直播时坐姿变了导致头部偏歪，随时坐正后点一次 **`🎯 校准中心`** 即可秒回正中。

---

### 4. 口播视频、封面与表情包素材导出 / Exporting Stills & Presets
- **透明底高清截图**：调好表情、换装、手势与机位后，点击 **`📸 导出当前姿态高清 PNG`** 即可保存无背景高清图，直接拿来做视频封面、切片立绘或二次加工表情包。
- **保存造型预设**：点击 **`💾 导出当前造型与动作 JSON`** 可导出当前全部滑杆与姿态参数，方便团队协作或复现固定镜头。

---

### 5. 常用快捷键一览 / Keyboard Shortcuts

| 快捷键 / Key | 功能 / Action |
| :---: | :--- |
| **`1` – `8`** | 直播/演示时快速盲切前 8 套表情 / Quick-switch expressions 1–8 |
| **`Space`** | 播放 / 暂停动作时间轴 / Play or pause motion timeline |
| **`0`** | 画面缩放与位置居中复位 / Reset zoom & pan |
| **`R`** | 重置全部参数、姿态与物理 / Reset all parameters & pose |
| **`B`** | 开关 Zipzi 2D 骨骼树与物理链叠加层 / Toggle 2D skeleton & physics chain overlay |
| **`W`** | 开关 WebGL 网格线框视图 / Toggle WebGL mesh wireframe |

---

### 6. 本地二次开发与重新打包 / Local Customization & Rebuild
```bash
# 1. 安装 Python 依赖 / Install dependencies
pip install -r requirements.txt

# 2. 解压 122 层透明底素材与 rig.json / Unzip the 122 RGBA layers
unzip gemini_catgirl_live2d_layers_122.zip -d .

# 3. 替换 layers/*.png 或修改 rig.json / studio_template.html 后，一键重新打包单文件 index.html
python build_studio_html.py
```

---

## 📁 拆件与结构 / Rig Breakdown & Repo Files

```text
.
├── index.html                            # 开箱即用的 WebGL2 演播室单文件（内置 122 层贴图，可直接部署 Pages）
├── studio_template.html                  # 演播室渲染引擎与 UI 源码（无 Base64，方便二次开发）
├── rig.json                              # 122 层锚点、骨骼层级、19 表情、6 换装与 12 动作关键帧数据
├── gemini_catgirl_live2d_layers_122.zip  # 122 张独立透明底 RGBA PNG 拆件 + rig.json
├── build_studio_html.py                  # 将图层与模板重新打包为单文件 index.html
├── build_live2d_project.py               # 透明件提取与 rig.json 生成脚本
├── preview_layers_exploded.png           # 122 层拆件与骨骼架构示意图
├── preview_expressions_grid.png          # 表情拆分总览图
├── demo_*.gif                            # 挥手 / 招财猫爪 / 星芒魔法 3 组实机动作 GIF
├── requirements.txt                      # Python 依赖（OpenCV / NumPy / Pillow）
├── LICENSE                               # 开源协议（代码 MIT / 美术素材 CC BY-NC-SA 4.0）
└── README.md                             # 本说明文档
```

---

## 🙏 致谢与声明 / Credits & Attribution

- **角色人设 / Character Design**：Gemini 社区猫娘人设由 **[@ZipZipPipe](https://github.com/lmy414/ai-chan-sheets)**（胖次狐）创作并公开，遵循 **CC BY-NC-SA 4.0** 非商业协议。
- **架构参考 / Architecture Reference**：分层思路与 WebGL 绑骨参考了社区项目 [@御坂16561号 / Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) 、[@苌萌萌 / InariNGT-Ofiicial/Live2D-AutoRig](https://github.com/InariNGT-Ofiicial/Live2D-AutoRig)，2D 骨骼树与物理约束架构参考了开源项目 [getzipzi/zipzi-2d](https://github.com/getzipzi/zipzi-2d)。
- **独立制作说明 / Originality**：本仓库内全部 122 层 RGBA 拆件、19 套表情、6 套换装、`rig.json` 绑骨数据及 WebGL2 演播室前端代码均为独立生成与编写，不与社区现有工程素材重叠。

---

## 📄 开源协议 / License

- **代码与脚本（`studio_template.html`、`rig.json`、`build_*.py` 及 `index.html` 引擎代码）**：采用 **MIT License** 开源，欢迎随便魔改二创。
- **角色立绘与 122 层 RGBA 拆件图**：遵循原人设协议 **CC BY-NC-SA 4.0**（署名-非商业性使用-相同方式共享），**仅限非商业用途**。
