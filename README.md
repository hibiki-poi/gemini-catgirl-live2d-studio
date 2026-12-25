# Gemini Catgirl Live2D Studio 🐱✨

[![WebGL2](https://img.shields.io/badge/Renderer-WebGL2-7c3aed?style=flat-square)](./index.html)
[![Layers](https://img.shields.io/badge/RGBA%20Layers-79-ec4899?style=flat-square)](#拆件与结构--rig-breakdown)
[![Expressions](https://img.shields.io/badge/Expressions-12-3b82f6?style=flat-square)](#表情与动作--expressions--motions)
[![Motions](https://img.shields.io/badge/Motions-12-10b981?style=flat-square)](#表情与动作--expressions--motions)
[![License](https://img.shields.io/badge/License-MIT%20%2F%20CC%20BY--NC--SA%204.0-f59e0b?style=flat-square)](./LICENSE)

> **中文简介**：给 Gemini 社区猫娘手搓的一整套 **79 层 Live2D 皮套工程 + 纯前端 WebGL2 交互演播室**。所有图层都是用 Banana 3 独立拆出来的透明底 PNG，不依赖 Cubism 编辑器，打开 `index.html` 就能直接在浏览器里看她眨眼、转头、晃耳朵、挥手比心、比招财猫爪，还能开绿幕录屏当简易皮套玩 ฅ( ̳• ·̫ • ̳ฅ)
>
> **English Intro**: A standalone **79-layer Live2D rig & pure-browser WebGL2 studio** built for the Gemini community catgirl. Every RGBA layer is freshly decomposed with Banana 3—no Cubism editor required. Just open `index.html` in your browser to interact with her live: eye/head tracking, 12 expressions, 12 keyframe motions, cat-paw & magic-orb poses, toggleable halo/glasses, and one-click PV showcase mode!

---

## 🎬 动作实机预览 / Live Motion Previews

| 挥手打招呼 · 独立手腕<br>Greet & Wave | 喵喵招财猫爪卖萌<br>Cat-Paw Nyan | 星芒星核魔法施放<br>Star Magic Cast |
| :---: | :---: | :---: |
| ![Greet Wave](./demo_greet_wave.gif) | ![Cat Paw](./demo_cat_paw.gif) | ![Star Magic](./demo_star_magic.gif) |

---

## 🧩 79 层透明底拆件与骨骼架构 / 79-Layer Decomposition & Rig

![79-Layer RGBA Decomposition & Rig](./preview_layers_exploded.png)

## 🎭 12 套独立表情拆分 / 12 Expressions Showcase

![12 Expressions Showcase](./preview_expressions_grid.png)

---

## 🎮 能玩到什么 / What's Inside

- **📷 浏览器本地摄像头实时面捕 / Built-in Webcam Face Tracking (MediaPipe)**
  - 点击顶部 `📷 面捕` 即可直接调用电脑摄像头，纯前端本地运算（视频画面不上传任何服务器），实时追踪转头（X/Y/Z）、单双眨眼、眼球视线、张嘴口型同步、挑眉和微笑猫耳抖动，附带画中画预览与 `🎯 校准中心` 按钮。
  - Click `📷 面捕` in the top bar for zero-install webcam face tracking powered by MediaPipe FaceLandmarker (100% local in-browser inference; no video is uploaded). Drives head yaw/pitch/roll, independent left/right blink & wink, gaze, mouth lip-sync, brow/ear perk, with a mini PiP preview and one-click center calibration.
- **真·拆件全身可动（79 层透明 RGBA） / 79 Independent Transparent RGBA Layers**
  - 不只是立绘整体晃动：拆出了三段后发、猫尾、星空衣摆缎带、独立左右腿（髋+膝联动）、独立褶裙、上半身躯干、前发刘海（带动态投影）、双猫耳、呆毛、粉金异色瞳，以及多套独立手臂与手腕。
  - Not a static PNG wobble: split into 3-segment rear hair, cat tail, starry coat ribbons, articulated left/right legs (hip + knee), independent pleated skirt, torso, bangs with dynamic forehead shadow, cat ears, ahoge, heterochromia eyes (pink/gold), and multi-pose articulated arms & wrists.
- **7 种手臂手势平滑切换 / 7 Smooth-Blended Arm & Wrist Poses**
  - 支持 `自然`、`挥手`、`比耶`、`双举`、`比心`、`招财猫爪`、`星芒魔法（带悬浮星核）`，切换带平滑淡入淡出，不会硬切穿帮。
  - Switch seamlessly between `Default`, `Wave`, `Peace`, `Both Up`, `Heart`, `Cat Paw`, and `Star Magic (with levitating star orb)` using smooth exponential cross-fading.
- **配饰自由开关 / Toggleable Props**
  - 顶部工具栏一键开关悬浮「💫 星环（Halo）」和「🕶️ 星芒半框眼镜（Glasses）」，跟着头部做 2.5D 透视联动。
  - Toggle the floating celestial halo and star-accent half-rim glasses anytime from the top bar, both tracked with 2.5D head perspective.
- **二阶弹簧阻尼手感 / 2nd-Order Spring-Damper Motion**
  - 动作和鼠标跟随全走二阶临界阻尼弹簧，起止有惯性和缓冲，头发、猫耳、褶裙和衣摆都会自然延迟甩动。
  - All parameters run on a critically-damped 2nd-order spring solver for $C^1$-continuous motion and natural follow-through on hair, ears, skirt, and ribbons.
- **12 套表情 + 12 组关键帧动作 + 一键 PV 连播 / 12 Expressions, 12 Motions & PV Showcase**
  - 键盘 `1-9 / 0 / - / =` 快速切表情，底部支持时间轴拖拽、倍速、循环、BPM 踩点律动，还可以点 `🎬 PV连播` 挂机欣赏全套动作；支持星云 / 暮紫 / 绿幕 / 透明背景和 WebM / PNG 导出。
  - Hotkeys `1-9 / 0 / - / =` for expressions, interactive timeline scrubber, speed/loop controls, BPM beat groove, 1-click `PV Showcase`, plus Nebula / Twilight / Green Screen / Transparent backgrounds and PNG / WebM export.

---

## 🎭 表情与动作 / Expressions & Motions

| 分类 / Category | 数量 / Count | 内容 / List |
| :--- | :---: | :--- |
| **表情 / Expressions** | 12 | 元气默认 (Default)、开心眯眼笑 (Happy)、俏皮猫嘴 (Wink/Cat)、星芒惊喜 (Surprised)、心动爱心眼 (Love)、调皮吐舌 (Blep)、害羞傲娇 (Shy)、软萌困倦 (Sleepy)、得意坏笑 (Smug)、委屈泪眼 (Cry)、鼓腮气呼呼 (Angry)、晕头转向 (Dizzy) |
| **手势 / Poses** | 7 | 自然 (Default)、挥手 (Wave)、比耶 (Peace)、双举 (Hands Up)、比心 (Heart)、招财猫爪 (Cat Paw)、星芒魔法 (Star Magic) |
| **动作 / Motions** | 12 | 星云待机呼吸、轻快踏步卖萌、星光摇摆舞步、挥手打招呼、心动爱心歪头杀、调皮吐舌比耶卖萌、星芒灵感大爆发、傲娇哼唧跺脚别过头、喵喵招财猫爪卖萌、星芒星核魔法施放、晕乎乎踉跄稳住、打哈欠软萌犯困 |
| **道具 / Props** | 3 | 悬浮星环 (`prop_halo`)、星芒眼镜 (`prop_glasses`)、悬浮星核 (`prop_star_orb`) |

---

## 🚀 怎么跑起来 / Quick Start

### 1. 直接打开玩 / Run in Browser (Zero Setup)
直接双击打开根目录里的 `index.html`（已内嵌全部 79 层 WebP 透明贴图，无需搭后端），或者在仓库 `Settings -> Pages` 开启 GitHub Pages（`main` 分支 `/` 根目录）即可在线访问。

Just open `index.html` directly in Chrome / Edge / Firefox / Safari (all 79 RGBA layers are bundled inside), or enable GitHub Pages (`main` branch, `/` root) to host it online.

### 2. 本地改代码重新打包 / Local Dev & Rebuild
```bash
# 安装 Python 依赖 / Install dependencies
pip install -r requirements.txt

# 解压 79 层透明 PNG 素材到当前目录 / Unzip the 79 RGBA layers
unzip gemini_catgirl_live2d_layers_79.zip -d .

# 修改 studio_template.html 或 rig.json 后重新打包单文件 index.html / Rebuild index.html
python build_studio_html.py
```

---

## 📁 拆件与结构 / Rig Breakdown & Repo Files

```text
.
├── index.html                           # 开箱即用的 WebGL2 演播室单文件（内置 79 层贴图，可直接部署 Pages）
├── studio_template.html                 # 演播室渲染引擎与 UI 源码（无 Base64，方便二次开发）
├── rig.json                             # 79 层锚点、骨骼层级、23 项参数、12 表情与 12 动作关键帧数据
├── gemini_catgirl_live2d_layers_79.zip  # 79 张独立透明底 RGBA PNG 拆件 + 原画底图
├── build_studio_html.py                 # 将图层与模板重新打包为单文件 index.html
├── build_live2d_project.py              # 透明件提取与 rig.json 生成脚本
├── preview_layers_exploded.png          # 79 层拆件与骨骼架构示意图
├── preview_expressions_grid.png         # 12 套表情拆分总览图
├── demo_*.gif                           # 挥手 / 招财猫爪 / 星芒魔法 3 组实机动作 GIF
├── requirements.txt                     # Python 依赖（OpenCV / NumPy / Pillow）
├── LICENSE                              # 开源协议（代码 MIT / 美术素材 CC BY-NC-SA 4.0）
└── README.md                            # 本说明文档
```

---

## 🙏 致谢与声明 / Credits & Attribution

- **角色人设 / Character Design**：Gemini 社区猫娘人设由 **[@ZipZipPipe](https://github.com/lmy414/ai-chan-sheets)**（胖次狐）创作并公开，遵循 **CC BY-NC-SA 4.0** 非商业协议。
- **架构参考 / Architecture Reference**：分层思路与 WebGL 绑骨参考了社区项目 [@御坂16561号 / Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) 与 [@苌萌萌 / InariNGT-Ofiicial/Live2D-AutoRig](https://github.com/InariNGT-Ofiicial/Live2D-AutoRig)。
- **独立制作说明 / Originality**：本仓库内全部 79 层 RGBA 拆件、12 套表情、`rig.json` 绑骨数据及 WebGL2 演播室前端代码均为独立生成与编写，不与社区现有工程素材重叠。

---

## 📄 开源协议 / License

- **代码与脚本（`studio_template.html`、`rig.json`、`build_*.py` 及 `index.html` 引擎代码）**：采用 **MIT License** 开源，欢迎随便魔改二创。
- **角色立绘与 79 层 RGBA 拆件图**：遵循原人设协议 **CC BY-NC-SA 4.0**（署名-非商业性使用-相同方式共享），**仅限非商业用途**。
