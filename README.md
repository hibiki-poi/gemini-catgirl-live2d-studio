# Gemini Catgirl Live2D Studio (79-Layer WebGL2 Rig)

[![WebGL2](https://img.shields.io/badge/Renderer-WebGL2-7c3aed?style=flat-square)](./index.html)
[![Layers](https://img.shields.io/badge/RGBA%20Layers-79-ec4899?style=flat-square)](#layer-architecture)
[![Expressions](https://img.shields.io/badge/Expressions-12-3b82f6?style=flat-square)](#expressions--motions)
[![Motions](https://img.shields.io/badge/Keyframe%20Motions-12-10b981?style=flat-square)](#expressions--motions)
[![License](https://img.shields.io/badge/License-MIT%20%2F%20CC%20BY--NC--SA%204.0-f59e0b?style=flat-square)](./LICENSE)

一套基于 **Banana 3 原生透明底拆分 + Python 自动绑骨 + 纯前端 WebGL2 渲染** 独立完成的 **Gemini 社区猫娘** 完整 Live2D 皮套工程与交互演播室。打开 `index.html` 即可在浏览器中直接实时互动、播放 12 组多通道关键帧动作与 PV 连播。

An independently generated **79-layer Live2D rig & WebGL2 interactive studio** for the Gemini community catgirl character, featuring native-transparent RGBA layer decomposition, 2nd-order critically-damped spring physics, independent wrist/lower-body articulation, and zero-backend single-file deployment.

---

## ✨ Core Features / 核心特性

- **79 层独立透明 RGBA 拆分**：覆盖后发三段、猫尾、星空衣摆缎带、双腿（髋+膝联动）、独立褶裙、上半身躯干、前发刘海（含动态投影）、双猫耳、呆毛、异色瞳（粉/金）、12 套独立眼口表情，以及多套独立手臂与手腕组件。
- **7 种 VTuber 手臂/手腕姿态平滑切换**：支持 `自然`、`挥手`、`比耶`、`双举`、`比心`、`招财猫爪`、`星芒魔法（含悬浮星核）`，采用指数交叉淡入淡出（`poseAlpha`），无生硬跳切。
- **可开关独立道具**：支持顶部工具栏一键开关悬浮「💫 星环（Halo）」与 2.5D 跟随「🕶️ 星芒眼镜（Glasses）」。
- **二阶临界阻尼弹簧物理引擎**：全参数采用二阶弹簧阻尼（$C^1$ 速度连续）驱动，结合布料/发丝/衣摆延迟跟随与下肢踏步联动，动作起止更柔顺自然。
- **12 套表情 + 12 组多通道关键帧动作 + 一键 PV 连播**：支持底部时间轴拖拽、倍速/循环播放、BPM 音乐律动、快捷键 `1-9/0/-/=` 切换表情，以及 `🎬 PV连播` 自动展示模式。
- **开箱即用 & 绿幕/透明导出**：单文件 `index.html`（内置全部 79 层 WebP RGBA 贴图）可直接部署到 GitHub Pages 或本地浏览器运行，支持星云 / 暮紫 / 绿幕 / 透明背景切换与 PNG / WebM 录制导出。

---

## 🚀 Quick Start / 快速开始

### 1. Direct Browser / GitHub Pages
直接用现代浏览器（Chrome / Edge / Safari / Firefox）打开根目录下的 `index.html`，或在仓库 `Settings -> Pages` 中启用 GitHub Pages（Branch: `main`, Folder: `/`）即可在线游玩。

### 2. Local Development / 本地二次开发与重新打包
```bash
# 1. Install Python dependencies
pip install -r requirements.txt

# 2. Extract the 79 transparent RGBA layers into the repo root
unzip gemini_catgirl_live2d_layers_79.zip -d .

# 3. Edit studio_template.html or rig.json, then rebuild index.html
python build_studio_html.py
```

---

## 📁 Repository Structure / 仓库结构

```text
.
├── index.html                           # 单文件 WebGL2 Live2D 交互演播室（内置 79 层贴图，可直接部署 Pages）
├── studio_template.html                 # 演播室 WebGL2 渲染引擎与 UI 源码（无 Base64，便于阅读与二次开发）
├── rig.json                             # 79 层绑定元数据（锚点、骨骼层级、23 项参数、12 表情、12 动作关键帧）
├── gemini_catgirl_live2d_layers_79.zip  # 79 个独立透明底 RGBA PNG 图层与原画底图
├── build_studio_html.py                 # 将 rig.json + layers/ + studio_template.html 打包为单文件 index.html
├── build_live2d_project.py              # 透明底拆分提取、网格/锚点标定与 rig.json 生成流水线
├── requirements.txt                     # Python 依赖清单
├── LICENSE                              # 双重开源协议（代码 MIT / 角色立绘图层 CC BY-NC-SA 4.0）
└── README.md                            # 项目说明文档
```

---

## 🎭 Expressions & Motions / 表情与动作一览

| 分类 | 数量 | 内容 |
| :--- | :---: | :--- |
| **表情 (Expressions)** | 12 | 元气默认、开心眯眼笑、俏皮猫嘴、星芒惊喜、心动爱心眼、调皮吐舌、害羞傲娇、软萌困倦、得意坏笑、委屈泪眼、鼓腮气呼呼、晕头转向 |
| **手势姿态 (Poses)** | 7 | 自然垂放、挥手、比耶、双举、比心、招财猫爪、星芒魔法（含悬浮星核） |
| **关键帧动作 (Motions)** | 12 | 星云待机呼吸、轻快踏步卖萌、星光摇摆舞步、挥手打招呼、心动爱心歪头杀、调皮吐舌比耶卖萌、星芒灵感大爆发、傲娇哼唧跺脚别过头、喵喵招财猫爪卖萌、星芒星核魔法施放、晕乎乎踉跄稳住、打哈欠软萌犯困 |
| **可开关道具 (Props)** | 3 | 悬浮星环 (`prop_halo`)、星芒半框眼镜 (`prop_glasses`)、悬浮星核 (`prop_star_orb`) |

---

## 🙏 Credits & Attribution / 致谢与声明

- **角色人设来源**：Gemini 社区猫娘人设由 **[@ZipZipPipe](https://github.com/lmy414/ai-chan-sheets)**（胖次狐）创作并公开，遵循 **CC BY-NC-SA 4.0** 非商业共享协议。
- **Live2D 架构参考**：分层与 WebGL 绑骨架构参考了社区开源项目 [@御坂16561号 / Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) 与 [@苌萌萌 / InariNGT-Ofiicial/Live2D-AutoRig](https://github.com/InariNGT-Ofiicial/Live2D-AutoRig)。
- **独立制作说明**：本仓库中的所有 79 层 RGBA 拆件图像、表情素材、`rig.json` 参数绑定数据及 WebGL2 演播室代码均为独立生成与编写。

---

## 📄 License / 开源协议

- **代码与工程脚本**（`studio_template.html`、`rig.json`、`build_*.py` 及 `index.html` 中的引擎代码）：采用 **MIT License** 开源。
- **角色图像与 79 层 RGBA 美术素材**：遵循原人设协议 **CC BY-NC-SA 4.0**（署名-非商业性使用-相同方式共享），**仅限非商业用途**。
