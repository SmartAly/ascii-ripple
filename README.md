> 🌐 **语言 / Language：** [🇨🇳 中文](./README.md) · [🇺🇸 English](./README.en.md)

<div align="center">

# 🌊 ASCII Ripple

### ASCII 波纹水面模拟 · Canvas 2D

*波方程水面模拟 · 字符明暗映射 · 鼠标激起涟漪 · 26 个实时参数*

<br>

[![License MIT](https://img.shields.io/badge/License-MIT-blue)](./LICENSE)
[![Canvas 2D](https://img.shields.io/badge/Render-Canvas%202D-orange)](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D)
[![Live Demo](https://img.shields.io/badge/Demo-Online-brightgreen?logo=githubpages)](https://smartaly.github.io/ascii-ripple/)

**👉 [在线预览 / Live Demo](https://smartaly.github.io/ascii-ripple/)** — GitHub Pages，打开即玩，鼠标划过水面激起涟漪。

<br>

<img src="./docs/preview.svg" width="760" alt="ASCII Ripple 预览：字符组成的波纹水面"/>

*预览图为波纹场的静态还原；实时交互见在线预览。*

</div>

---

用 ASCII 字符渲染一片可交互的水面：底层是经典的波方程（wave equation）高度场模拟，
每个网格单元的高度与坡度映射为字符的明暗与颜色，鼠标移动、点击、拖拽都会激起涟漪，
还有自动雨滴、字符扰动（scramble）、边缘吸收等效果。
**单文件**（`index.html`），内置 26 个参数的调试面板与可复制的 React 组件代码。

> 本项目为独立复刻实现，灵感来自 React Bits Pro 的 ASCII Ripple 效果，
> 与 React Bits 官方无隶属关系；代码为原创实现。

## 🔑 关键词 / Keywords

**中文：** ASCII 波纹 · 字符水面 · 波方程模拟 · Canvas 2D · 鼠标涟漪 · 字符画动画 · 交互背景 · 网页动效
**English：** ascii ripple · ascii water simulation · wave equation · canvas 2d · mouse ripple · character art animation · interactive background · web effect

## 效果预览

- 鼠标**划过/点击/拖拽**水面激起涟漪，波纹自然扩散、反射、衰减
- **自动雨滴**随机落点，持续泛起小波纹
- 字符集、字号、行高、颜色（文字/波峰/波谷）全部可调
- 物理参数：波速、阻尼、黏度、边缘吸收、折射、坡度增益
- 字符扰动（scramble）与抖动（dither）营造数字噪声质感
- 内置**可复制的 React 组件代码**，一键带走集成到自己的项目

## 快速开始

直接用浏览器打开 `index.html` 即可（页面外壳用了 Tailwind / Google Fonts CDN，
需要联网加载样式；模拟核心为原生 Canvas 2D）：

```bash
open index.html            # macOS
# 或起个静态服务器：python3 -m http.server
```

## 实现要点

1. **波方程高度场**：双缓冲高度图，每步按邻居平均与阻尼更新，
   经典的 `next = (left+right+up+down)/2 - prev` 水面模拟。
2. **字符映射**：高度与坡度（梯度）共同决定字符密度与亮度，
   波峰/波谷双色插值，暗角（vignette）压边。
3. **交互注入**：指针位置按半径与强度向高度场注入扰动，
   拖拽轨迹连续激波；雨滴为随机单点注入。
4. **边缘吸收**：边界单元额外衰减，减少生硬反射（也可关掉看反射效果）。

## 技术栈

- Canvas 2D + Vanilla JS（模拟与渲染核心）
- Tailwind CSS / Google Fonts via CDN（仅演示外壳）

## 作者的其他项目

- [Starry](https://app.starry.design/) — 把一句话变成可编辑 UI 的 AI 设计工具

## License

[MIT](./LICENSE)

---

<p align="center">
  <sub>🌊 ASCII Ripple · ASCII 波纹水面模拟</sub>
</p>
