# 🧊 涛涛的匣子

> 🪐 一个漂浮在星空中的 3D 玻璃匣子 · 李建涛的个人项目导航站

<div align="center">

![Three.js](https://img.shields.io/badge/Three.js-0.160.0-000000?style=flat-square&logo=three.js&logoColor=white)
![WebGL](https://img.shields.io/badge/WebGL-实时渲染-990000?style=flat-square&logo=webgl&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-可安装·可离线-5A0FC8?style=flat-square&logo=pwa&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-在线部署-181717?style=flat-square&logo=github&logoColor=white)
![零构建](https://img.shields.io/badge/零构建-clone%20即跑-1f6feb?style=flat-square)
![开源](https://img.shields.io/badge/开源-免费二开-2ea44f?style=flat-square)

**🌐 在线体验：https://lijiantao0.github.io/**

</div>

「涛涛的匣子」是一个基于 **Three.js** 打造的 3D 交互式作品集网站。二十个半透明的玻璃匣子悬浮在暗色星空中，各自**呼吸、自转、发光**，点击即可打开对应的项目。

它是我的个人项目导航站，同时也是一款 **PWA 应用**——可以安装到手机主屏幕，离线也能使用。

> 💡 **免费开源**：本项目代码可免费使用、学习与二次开发，欢迎 Star ⭐

---

## 📑 目录

- [✨ 项目简介](#-项目简介)
- [🎁 功能特性](#-功能特性)
- [🛠️ 技术栈](#️-技术栈)
- [🧠 技术实现亮点](#-技术实现亮点)
- [📁 文件结构](#-文件结构)
- [🚀 快速开始](#-快速开始)
- [🖊️ 添加新项目](#️-添加新项目)
- [☁️ 部署到 GitHub Pages](#️-部署到-github-pages)
- [📱 安装为应用（PWA）](#-安装为应用pwa)
- [🗺️ 版本历史](#️-版本历史)
- [🧭 未来规划](#-未来规划)
- [❓ 常见问题](#-常见问题)
- [🤝 贡献与支持](#-贡献与支持)
- [📄 License](#-license)

---

## ✨ 项目简介

### 为什么叫「涛涛的匣子」？

每个人都有自己的珍宝——一个项目、一段代码、一次尝试。我把它们小心翼翼地装进透明的玻璃匣子，放进星空里，让它们自己发光。

**点击任意一个匣子**，它就会旋转、绽放光芒，然后带你走进对应的项目世界。

### 它是什么？

| 身份 | 说明 |
|------|------|
| 🧊 3D 作品集 | 20 个玻璃匣子 + 1 个中心特展，数据驱动生成 |
| 🗺️ 项目导航 | 一个入口，串联所有个人项目 |
| 📱 PWA 应用 | 可安装到主屏幕，离线可用 |
| 📖 开源示例 | 零构建、易上手，适合学习 Three.js |

---

## 🎁 功能特性

- **3D 玻璃匣子阵列** — 内圈 6 + 外圈 8 + 远圈 6，共 20 个数据驱动的项目卡片，外加 1 个中心特展
- **独立动画节奏** — 每个匣子拥有独立的色相、呼吸周期、自转速度，构成错落有致的"呼吸感"视觉群
- **细腻的材质表现** — 玻璃面板使用物理材质（半透明折射 + 清漆涂层），内部发光核心 + 外溢辉光叠加
- **悬停链式辉光** — 悬停一个匣子时，相邻 3 个匣子产生联动辉光
- **点击开启动画** — 点击匣子播放旋转发光动画后跳转对应项目链接
- **沉浸式粒子环境** — 星空闪烁、飘带摆动、星云云团、漂浮灰尘、地板涟漪、随机连接线
- **多层级灯光系统** — 环境光 + 聚光灯 + 5 个彩色点光源 + 4 角戏剧性聚光 + 匣子内部自发光
- **Bloom 泛光模拟** — 叠加混合 + 2D Canvas 模糊层，实现柔和光晕扩散
- **移动端触控适配** — 滑动/点击判定、性能降级（减少粒子、关闭飘带）、底部浮动按钮
- **PWA 离线支持** — Service Worker 缓存，可安装、可离线访问

---

## 🛠️ 技术栈

| 类别 | 技术 |
|------|------|
| 3D 渲染 | Three.js 0.160.0（CDN + importmap 加载） |
| 标签渲染 | CSS2DRenderer |
| 相机控制 | OrbitControls（自动旋转 + 阻尼） |
| 界面 | 原生 HTML / CSS / JavaScript（零构建工具） |
| 后处理 | ACES 电影色调映射 + 叠加混合 + Canvas 模糊（自研方案） |
| PWA | manifest.json + Service Worker |

---

## 🧠 技术实现亮点

- **数据驱动架构**：项目列表全部由 `data.json` 驱动，添加/修改项目无需改动一行代码，内容与逻辑完全解耦
- **零依赖构建**：不使用任何打包工具，通过 `importmap` 从 CDN 引入 Three.js，clone 下来就能跑
- **灯光矩阵**：环境光 + 聚光灯 + 5 个彩色点光源 + 4 角戏剧性聚光 + 每个匣子内部自发光，营造丰富层次
- **性能分级**：移动端降低像素比、削减粒子数量、关闭飘带与星云，桌面端开启全特效，兼顾画质与流畅度
- **默认配置回退**：`data.json` 加载失败时自动回退到内置默认配置，页面永不白屏
- **生命周期管理**：页面隐藏时暂停涟漪/连接线定时器，恢复时重启，避免后台资源浪费

---

## 📁 文件结构

```
├── index.html      # 单页入口（Three.js CDN + importmap）
├── main.js         # 核心逻辑：场景、匣子、动画、交互、粒子系统
├── style.css       # 样式：光斑背景、光标、移动端按钮、响应式
├── data.json       # 项目数据配置（内容与代码解耦）
├── manifest.json   # PWA 应用清单
├── sw.js           # Service Worker（离线缓存）
└── icon-512.png    # 应用图标
```

---

## 🚀 快速开始

### 环境要求

- 任意现代浏览器（Chrome / Edge / Safari / Firefox）
- 本地服务器（Python 或 Node.js 任选其一）

### 克隆并运行

```bash
# 1. 克隆仓库
git clone https://github.com/LiJianTao0/LijianTao0.github.io.git
cd LijianTao0.github.io

# 2. 启动本地服务器（二选一）
# 方式一：Python
python -m http.server 8080

# 方式二：Node
npx serve .
```

然后访问 `http://localhost:8080` 即可。

> ⚠️ 直接用 `file://` 双击打开 `index.html` 可能导致 `data.json` 加载失败（浏览器对 fetch 的限制）。不过代码内置了默认配置回退，页面仍能正常渲染。

---

## 🖊️ 添加新项目

打开 `data.json`，找到 `projects` 数组，追加或修改条目即可，**无需改动任何代码**：

```json
{
  "id": "21",
  "name": "我的新项目",
  "url": "https://example.com",
  "hue": 0.18,
  "breatheCycle": 4.5,
  "rotSpeed": 0.08
}
```

| 字段 | 说明 |
|------|------|
| `id` | 项目序号 |
| `name` | 显示在匣子上方的标签文字 |
| `url` | 点击匣子后跳转的链接（新标签页打开） |
| `hue` | 色相值（0–1），用于光色微调 |
| `breatheCycle` | 呼吸动画周期（秒） |
| `rotSpeed` | 自转速度与方向（负数为反向） |

> 💡 `specialProject` 字段用于配置中心的特展项目。想加第 21 个匣子？直接往 `projects` 数组追加对象即可，匣子会自动排入环形布局。

---

## ☁️ 部署到 GitHub Pages

本仓库即部署在 GitHub Pages 上：

1. 将代码推送到 `<用户名>.github.io` 仓库的 `main` 分支
2. 在仓库 **Settings → Pages** 中确认 Source 为 `Deploy from a branch` 且分支为 `main`
3. 等待数分钟，即可通过 `https://<用户名>.github.io` 访问

---

## 📱 安装为应用（PWA）

- **iOS / 安卓**：在浏览器中打开网站，通过「添加到主屏幕」安装
- **桌面端**：Chrome / Edge 地址栏右侧点击安装图标

安装后即可离线访问，体验原生应用般的独立窗口启动。

---

## 🗺️ 版本历史

| 版本 | 主题 | 亮点 | 状态 |
|------|------|------|------|
| v1.0.0 | 暗色 | 首个版本，单文件架构，打开即用 | 已归档 |
| v2.0.0 | 玻璃 | 玻璃材质、悬停链式辉光、粒子环境、构建流程 | 已归档 |
| v3.0.0 | 黑曜石 | 架构重构、灯光与辉光增强、移动端性能降级 | 已归档 |
| v4.0.1 | 墨金玻璃 | 修复点击跳转后匣子名字消失；接入本地图库管理器 / 文件夹加密器 / 作品集展示 | ✅ 当前推荐 |
| v4.0.0 | 墨金玻璃 | 黑曜石底色 × 墨金玻璃质感，视觉全面升级 | 已归档 |

> 📦 各版本安装包见 [Releases](https://github.com/LiJianTao0/LijianTao0.github.io/releases)。

---

## 🧭 未来规划

- [ ] 更多主题配色（霓虹 / 暖阳 / 极光 …）
- [ ] 项目分类筛选与搜索
- [ ] 匣子详情弹窗（项目介绍、技术标签）
- [ ] 可视化配置面板，免手改 JSON
- [ ] 英文版界面

> 💡 有想法？欢迎提 Issue 或直接提交 PR！

---

## ❓ 常见问题

**Q：为什么直接双击 index.html 打开，项目列表是空的？**
A：浏览器对 `file://` 协议下的 `fetch` 请求有限制。请使用本地服务器（见「快速开始」）或直接部署到 GitHub Pages。

**Q：如何修改标题「涛涛的匣子」？**
A：修改 `data.json` 中的 `title` 字段，以及 `index.html` 的 `<title>`、`manifest.json` 的 `name`。

**Q：想增加第 21 个匣子怎么办？**
A：直接往 `projects` 数组追加一个对象即可，匣子会自动排入环形布局，无需改代码。

**Q：移动端效果和桌面端一样吗？**
A：移动端做了性能降级优化（更少粒子、无飘带/星云），保证流畅度；交互改为触摸判定，并显示底部浮动按钮。

**Q：可以直接把代码用于自己的项目吗？**
A：可以。本项目免费开源，允许学习、修改与二次开发，注明来源即可。

---

## 🤝 贡献与支持

- ⭐ 觉得不错？点个 **Star** 就是最大的支持
- 🐛 遇到问题？提交 [Issue](https://github.com/LiJianTao0/LijianTao0.github.io/issues)
- 🔀 想一起完善？Fork 后提交 Pull Request

---

## 📄 License

本项目代码可供免费使用，允许学习、修改与二次开发。
