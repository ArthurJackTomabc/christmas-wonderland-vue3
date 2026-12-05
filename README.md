<div align="center">

# 圣诞奇境 · Vue3 Edition

**致你的圣诞来信 · A Christmas Letter to You**

一座可以走进去的电影级 3D 圣诞奇境——用 **Vue 3 + Vite** 重构 UI 层，Three.js 场景引擎 1:1 复用。

[![Live Demo](https://img.shields.io/badge/在线预览-Cloudflare%20Pages-f38020?style=flat-square)](https://christmas-wonderland-vue3.pages.dev/)
[![Vue](https://img.shields.io/badge/Vue-3.5-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)](https://vuejs.org/)
[![Three.js](https://img.shields.io/badge/Three.js-r180-black?style=flat-square)](https://threejs.org/)
[![Vite](https://img.shields.io/badge/Vite-7-646CFF?style=flat-square)](https://vite.dev/)
[![MediaPipe](https://img.shields.io/badge/MediaPipe-Hand%20Tracking-0097A7?style=flat-square)](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker)
[![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)](./LICENSE)

[**🎄 在线预览 · Live Demo**](https://christmas-wonderland-vue3.pages.dev/)

</div>

## 📸 画面预览 / Screenshots

<p align="center">
  <a href="screenshot/01-wonderland-panorama.jpg"><img src="screenshot/01-wonderland-panorama.jpg" alt="奇境全景" width="92%"></a>
</p>
<p align="center"><sub><b>奇境全景</b> — 12 米圣诞树、水晶城堡、极光穹顶、镜面冰湖与极光摩天轮</sub></p>

<table>
  <tr>
    <td align="center" width="50%"><a href="screenshot/02-aurora-plaza.jpg"><img src="screenshot/02-aurora-plaza.jpg" alt="极光广场" width="100%"></a><br><sub><b>极光广场 · 开放探索</b></sub></td>
    <td align="center" width="50%"><a href="screenshot/03-heart-photo-wall.jpg"><img src="screenshot/03-heart-photo-wall.jpg" alt="爱心照片墙" width="100%"></a><br><sub><b>3D 照片爱心墙</b></sub></td>
  </tr>
  <tr>
    <td align="center" width="50%"><a href="screenshot/04-floating-gallery.jpg"><img src="screenshot/04-floating-gallery.jpg" alt="悬浮画廊" width="100%"></a><br><sub><b>悬浮轨道画廊</b></sub></td>
    <td align="center" width="50%"><a href="screenshot/05-christmas-letter.jpg"><img src="screenshot/05-christmas-letter.jpg" alt="圣诞来信" width="100%"></a><br><sub><b>火漆圣诞来信</b></sub></td>
  </tr>
</table>

> 截图为场景引擎的实机画面；Vue3 版完整复刻同一套视觉，照片画廊展示的是 10 张冬日记忆插画。

## ✨ 特性 / Features

- 🎄 **电影级实时 3D 场景** — 12 米圣诞树、24 米冰晶宫殿、极光穹顶、镜面冰湖、极地列车、旋转木马与摩天轮，纯 Web 实时渲染（Three.js + Vite）。
- 💌 **高定火漆来信** — 首屏拆信 → 写下心愿 → 启幕奇境，心愿在步入时化作天灯升空。
- 🖼️ **3D 照片爱心墙与悬浮画廊** — 10 张照片挂在树上与爱心墙上，支持点击放大、滚轮翻页、分类筛选与本地上传。
- ✋ **12 种摄像头手势魔法** — MediaPipe 手部追踪，张掌散开、握拳聚合、捏合摘星等，纯本地识别、视频不上传。
- 🕹️ **开放世界探索** — WASD 移动、冲刺跳跃、四种武器与礼花炮，GTA 式行动 HUD 与小地图雷达。
- 🎆 **盛典大秀与粒子魔法** — 36 秒多幕大秀、多层烟花、指针星尘与环境音效。
- 🧩 **Vue3 组件化 UI** — 15 个 SFC 组件承载界面，Three.js 引擎在 `onMounted` 后接管，二者解耦。
- 📦 **UE5 级资产管线** — 支持把本地 `.glb` / `.gltf` / `.hdr` 拖进画面实时替换。

## 🏗️ 架构 / Architecture

```
┌─────────────────────────────────────────┐
│  Vue 3 App (App.vue)                    │
│  ├── 15 个 SFC 组件（UI 层，保留 DOM id）│
│  └── onMounted → bootScene()            │
├─────────────────────────────────────────┤
│  Three.js Engine (src/engine/*.js)      │
│  ├── scene.js  场景总控 / 渲染循环        │
│  ├── tree.js / environment.js / ...     │
│  └── gestures.js / gallery.js / ...     │
└─────────────────────────────────────────┘
```

3D 引擎与框架无关，因此从原版原样复用、视觉零偏差；Vue 3 负责 UI 组件化与生命周期编排。

## 🚀 本地运行 / Quick Start

```bash
# 需要 Node.js >= 20.19
git clone https://github.com/ArthurJackTomabc/christmas-wonderland-vue3.git
cd christmas-wonderland-vue3
npm install
npm run dev
```

打开 http://localhost:5175/ 。生产构建：`npm run build`（输出 `dist/`），本地预览：`npm run preview`。

## 🎮 操作 / Controls

| 操作 | 说明 |
|---|---|
| 拆信 → 启幕 | 首次进入点击火漆印，写心愿后点「启幕冬夜奇境」 |
| `1`–`6` / `M` / `P` / `F` | 施放魔法 / 切换氛围 / 星辰爱心 / 开放探索 |
| 顶部氛围栏 | 极光 · 玫瑰蓝调 · 银月 · 炉火四套光影 |
| 底部镜头轨 | 全景 / 画廊 / 爱心墙 / 列车 / 摩天轮 / 木马 / 星尖 |
| 手势摄像头 | 在 `localhost` 或 HTTPS 下可启用，局域网 HTTP 会被浏览器拦截 |

## 🎨 自定义 / Customize

- **换照片**：替换 `public/photos/new/` 下 10 张图片，修改 `src/engine/gallery.js` 的标题与文案；3D 相框与爱心墙自动读取。
- **改文案**：编辑 `index.html`（信件与心愿文案）及各 Vue 组件模板。
- **改氛围**：`src/engine/environment.js` 的 `MOOD_PRESETS`。
- **部署**：`npm run build` 生成 `dist/`。本项目 `vite.config.js` 已设 `base: './'`，可部署在根路径或子路径。

## 📁 目录结构 / Structure

| 路径 | 说明 |
|---|---|
| `src/App.vue` | 根组件，组装 UI 并在 `onMounted` 启动引擎 |
| `src/components/` | 15 个 Vue 3 单文件组件 |
| `src/engine/` | 22 个 Three.js 场景模块（1:1 复用） |
| `src/style.css` | 全站样式 |
| `public/photos/new/` | 10 张冬日记忆照片 |
| `public/assets/` | 模型 / HDRI 资产清单 |
| `screenshot/` | 场景实机截图 |

## 🙏 致谢 / Credits

原项目作者 [@oxomkbk](https://github.com/oxomkbk)（[原始仓库](https://github.com/oxomkbk/3D-Christmas-Tree)），感谢其开源的场景实现。本仓库在其基础上进行 Vue 3 工程化复刻，并替换为私人冬日记忆照片。

## 📄 许可证 / License

[MIT](./LICENSE)
