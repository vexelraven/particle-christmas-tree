# 粒子圣诞树 · Lavender Aurora

一个可直接打开的单文件 3D 粒子圣诞树。深蓝夜空、薰衣草紫与雾霾蓝的树体、蓝紫色极光、飘雪、手写圣诞祝福，支持拖动旋转和缩放。

**在线预览**：https://vexelraven.github.io/particle-christmas-tree/

![preview](preview.png)

## 效果

- 银星触地后激起粒子波纹，粒子沿螺旋上升，逐圈汇聚成树。
- 树体从底部的雾霾蓝渐变到顶部的薰衣草紫，带柔和辉光。
- 紫罗兰色极光在夜空流动，雪花缓慢飘落。
- 枝间有彩灯、铃铛、雪花和环绕树身的灯带；树顶是一颗发光五角星。
- 左侧手写体 **Merry Christmas**；手机竖屏时自动移到树的上方。
- 拖动旋转视角，滚轮或双指捏合缩放。

## 配色

| 用途 | 颜色 |
| --- | --- |
| 夜空背景 | `#141833` |
| 薰衣草紫 | `#C3B4E0` |
| 丁香紫 | `#D8CBEA` |
| 雾霾蓝 | `#AECBE3` |
| 婴儿蓝 | `#CFE1F0` |

## 使用

直接用现代浏览器打开 `index.html`。无需安装依赖，也无需联网；Three.js 与全部脚本都已内联在这个 HTML 里。

## 技术

- Three.js WebGL 渲染，单文件离线运行。
- 自定义 GLSL 粒子着色器与极光幕布。
- 粒子汇聚/星芒/雪花的入场时间线。
- 响应式布局，适配桌面与手机竖屏。

## 文件

- `index.html`：完整的单文件成品。
- `preview.png`：桌面端预览图。
- `LICENSE-interactive-xmas-tree.txt`、`LICENSE-three.txt`：上游素材与 Three.js 的许可。

## 来源与许可

本项目的场景结构与“银星与极光”模板来自 [1250422131/noel-particle-tree](https://github.com/1250422131/noel-particle-tree)，其 README 注明部分粒子采样参考 [HairuFan/interactive-xmas-tree](https://github.com/HairuFan/interactive-xmas-tree)，作者 B 站主页为 [萌新杰少](https://space.bilibili.com/351201307)。

本仓库在此基础上做了离线打包与配色改造：去掉了编辑器、滚动祝福、照片和音乐，替换为薰衣草紫/雾霾蓝配色，并调整了树体、彩灯、铃铛、雪花、极光、树干与手写祝福的颜色。上游代码与素材的许可见仓库内的两个 LICENSE 文件；使用或再分发前请先阅读它们。
