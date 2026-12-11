# 来源与改动记录

## 上游

- 项目：[1250422131/noel-particle-tree](https://github.com/1250422131/noel-particle-tree)
- 模板：`silver`（银星与极光）
- 主题：由 `ice` 改为 `lavender`
- 上游 README 注明部分粒子采样参考 [HairuFan/interactive-xmas-tree](https://github.com/HairuFan/interactive-xmas-tree)。

## 本仓库改动

- 将 `scene.html` 打包为单文件 `index.html`：内联 Three.js、树体、极光、银饰、祝福脚本；移除编辑器、照片、音乐、滚动祝福和汉字取样依赖。
- 保留一个隐藏的祝福占位节点，以兼容上游 `greeting.js` 的初始化逻辑。
- 背景改为 `#141833`，树体改为薰衣草紫到雾霾蓝的渐变，彩灯、铃铛、雪花、灯带、树干、极光、手写祝福全部替换为 `#C3B4E0 / #D8CBEA / #AECBE3 / #CFE1F0` 色系。
- 调整树体粒子亮度与树冠高光，保留银星、极光流动、粒子汇聚和飘雪动画。
- 响应式处理：桌面端祝福在左侧，手机竖屏时祝福在树的上方。

## 构建

成品是仓库根目录的 `index.html`，直接用浏览器打开即可。构建源文件与上游完整工程未包含在本仓库中，以避免带入编辑器/音频等无关资源。

## 许可

- `LICENSE-interactive-xmas-tree.txt`：上游粒子采样参考项目的许可。
- `LICENSE-three.txt`：Three.js 的 MIT 许可。
- 其他上游代码与素材的许可请以 [上游仓库](https://github.com/1250422131/noel-particle-tree) 为准。
