# Gemini Catgirl Live2D Studio · 基米奈猫娘

**开源 122 层 WebGL2 Live2D 皮套与本地面捕工作台** · Open-Source 122-Layer WebGL2 Live2D Rig & Local Face-Tracking Studio

[![Version](https://img.shields.io/badge/Release-v8.0-6366f1?style=flat-square)](./rig.json)
[![WebGL2](https://img.shields.io/badge/Renderer-WebGL2%20Stencil%20Clip-7c3aed?style=flat-square)](./index.html)
[![Layers](https://img.shields.io/badge/RGBA%20Layers-122-ec4899?style=flat-square)](#拆件与结构--rig-breakdown)
[![Expressions](https://img.shields.io/badge/Expressions-19-3b82f6?style=flat-square)](#表情换装与动作--expressions-outfits--motions)
[![Outfits](https://img.shields.io/badge/Outfits-6-f43f5e?style=flat-square)](#表情换装与动作--expressions-outfits--motions)
[![Motions](https://img.shields.io/badge/Motions-12-10b981?style=flat-square)](#表情换装与动作--expressions-outfits--motions)
[![License](https://img.shields.io/badge/License-MIT%20%2F%20CC%20BY--NC--SA%204.0-f59e0b?style=flat-square)](./LICENSE)

> **中文简介**：给 Gemini 社区猫娘手搓的一整套 **v8.0 122 层 Live2D 皮套工程 + 纯前端 WebGL2 交互演播室**。所有图层均独立拆为透明底 RGBA PNG，不依赖 Cubism 编辑器，打开 `index.html` 就能直接在浏览器里玩转 **19 套表情、6 套一键换装（含 Claude / GPT / DeepSeek 社区 AI 娘联动服饰）、12 组动作、WebGL2 模板眼白防漏瞳裁剪**，还自带纯本地 **MediaPipe 摄像头面捕** 与绿幕录屏 ฅ( ̳• ·̫ • ̳ฅ)
>
> **English Intro**: A standalone **v8.0 122-layer Live2D rig & pure-browser WebGL2 studio** built for the Gemini community catgirl. No Cubism editor required—just open `index.html` in your browser for **19 expressions, 6 switchable outfits (including Claude / GPT / DeepSeek AI-chan crossovers), 12 keyframe motions, GPU stencil-buffer sclera clipping, synced eyelash blinking, smooth vowel lip-sync**, and zero-install **local MediaPipe webcam face tracking**!

---

## ✨ v8.0 核心更新 / What's New in v8.0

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

## 🚀 怎么跑起来 / Quick Start

### 1. 直接打开玩 / Run in Browser (Zero Setup)
直接双击打开根目录里的 `index.html`（已内嵌全部 122 层 WebP 透明贴图，无需搭后端），或在仓库 `Settings -> Pages` 开启 GitHub Pages（`main` 分支 `/` 根目录）在线访问。

Just open `index.html` directly in Chrome / Edge / Firefox / Safari (all 122 RGBA layers are bundled inside), or enable GitHub Pages (`main` branch, `/` root) to host it online.

### 2. 本地改代码重新打包 / Local Dev & Rebuild
```bash
# 安装 Python 依赖 / Install dependencies
pip install -r requirements.txt

# 解压 122 层透明 PNG 素材到当前目录 / Unzip the 122 RGBA layers
unzip gemini_catgirl_live2d_layers_122.zip -d .

# 修改 studio_template.html 或 rig.json 后重新打包单文件 index.html / Rebuild index.html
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
- **架构参考 / Architecture Reference**：分层思路与 WebGL 绑骨参考了社区项目 [@御坂16561号 / Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) 与 [@苌萌萌 / InariNGT-Ofiicial/Live2D-AutoRig](https://github.com/InariNGT-Ofiicial/Live2D-AutoRig)。
- **独立制作说明 / Originality**：本仓库内全部 122 层 RGBA 拆件、19 套表情、6 套换装、`rig.json` 绑骨数据及 WebGL2 演播室前端代码均为独立生成与编写，不与社区现有工程素材重叠。

---

## 📄 开源协议 / License

- **代码与脚本（`studio_template.html`、`rig.json`、`build_*.py` 及 `index.html` 引擎代码）**：采用 **MIT License** 开源，欢迎随便魔改二创。
- **角色立绘与 122 层 RGBA 拆件图**：遵循原人设协议 **CC BY-NC-SA 4.0**（署名-非商业性使用-相同方式共享），**仅限非商业用途**。
