# 轮毂改装计算器 | 轮胎升级适配工具 | Wheel Fitment Calculator

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Pages Status](https://img.shields.io/badge/GitHub-Pages-blue)](https://cqjordan.github.io)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

> 专业的轮毂轮胎改装计算器，支持ET值、J值、轮胎尺寸对比，可视化展示凸出/缩入效果，预估速度表误差。

**在线体验**：https://cqjordan.github.io

## 📖 项目简介

当你想升级轮毂或轮胎时，最头疼的问题就是：**新轮毂会不会蹭到避震？轮胎尺寸变了，速度表还准吗？**

本项目是一个**完全开源的前端工具**，输入原厂和改装轮毂/轮胎的参数，即可：
- ✅ 对比 **ET值、J值、PCD**
- ✅ 计算轮胎升级后的 **速度表误差**
- ✅ **可视化**展示轮毂凸出/缩入翼子板的效果
- ✅ 预置多款热门车型数据（高尔夫7、宝马3系等）

## 🚀 在线使用

👉 **[点击打开轮毂改装计算器](https://cqjordan.github.io)** 👈

无需安装，打开即用，手机/电脑都适配。

## 📊 核心计算项

| 参数 | 说明 | 改装影响 |
|------|------|----------|
| **ET值** (偏距) | 轮毂安装面到中心线的距离 | ET越小，轮毂越往外凸 |
| **J值** (宽度) | 轮辋的宽度（英寸） | 影响能安装多宽的轮胎 |
| **PCD** (孔距) | 螺栓孔的圆周直径 | 必须与原车一致 |
| **轮胎尺寸** | 如 `225/40R18` | 决定总直径和速度表误差 |

## 🖥️ 本地运行

如果你想在本地修改或学习代码：

```bash
git clone https://github.com/cqjordan/cqjordan.github.io.git
cd cqjordan.github.io
# 直接在浏览器打开 index.html 即可
