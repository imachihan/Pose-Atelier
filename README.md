# Pose Atelier · 姿势工作台

**制作人　今町半**

画画时，我想把草图放在骨架后面，照着草图摆出姿势，再换个角度看看人体的透视。我在网上搜过一些相关项目，也看了它们的代码，但没找到完全符合自己需求的工具。于是，我做了 Pose Atelier。

[在线打开姿势工作台](https://imachihan.github.io/Pose-Atelier/) · [查看收起侧栏后的界面](Collapsed.png)

![姿势工作台的骨架编辑、三维预览和模型调节面板](Preview.png)

本工具采用 Vibe Coding 方式制作，由 AI 辅助编写代码、调试和测试。参考图和自定义模型在浏览器本地读取。标点模式根据你手动标出的关节计算姿势，不使用 AI 自动识别图片。

## 快速开始

1. 直接打开[在线版](https://imachihan.github.io/Pose-Atelier/)。如需离线使用，下载[项目压缩包](https://github.com/imachihan/Pose-Atelier/archive/refs/heads/main.zip)，解压后用 Chrome 或 Edge 打开 `index.html`，无需安装。
2. 在左侧导入参考图，拖动关节或使用旋转圆弧调整姿势。也可以进入「标点」，标出主要关节，预览自动连线结果后再应用。
3. 在右侧查看同步模型。点画面右边缘的「调节」标签，可以修改体型、材质、灯光和显示设置。再次点击即可收起。
4. 在「显示」中导出 PNG，或点击右上角「导出 BVH」。BVH 只记录骨架与当前姿势，不包含模型、贴图或参考图。

## 使用自己的模型

从「调节 → 模型调节 → 体型 → 我的模型」导入 GLB 或 FBX。模型需要已有蒙皮，并能匹配工作台使用的 22 个关节及其层级。支持识别 Mixamo 和 Quaternius 的常见骨骼命名。建议使用 T 姿、内嵌贴图的 GLB。

导入后可在「女性」「男性」「我的」之间切换。自定义模型保留自身的体型和材质。文件在浏览器本地读取，刷新页面后需重新导入。工作台无法直接读取 CSP 的 .clip 或 .cs3c 文件。

## 素材与技术来源

- **人体模型、骨架与贴图**来自 Quaternius 的 [Universal Base Characters](https://quaternius.com/packs/universalbasecharacters.html)。工作台使用 Superhero Female 和 Superhero Male，以及配套的基础色与法线贴图。原素材采用 [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/deed.zh-hans)，本项目从 [zongjunlv/FPS 的素材目录](https://github.com/zongjunlv/FPS/tree/HEAD/Assets/ThirdParty/Quaternius/UniversalBaseCharacters) 取得文件并转换为离线资源。
- **三维渲染和模型导入**使用 [Three.js](https://threejs.org/) r170，以及同版本的 [GLTFLoader](https://github.com/mrdoob/three.js/blob/r170/examples/jsm/loaders/GLTFLoader.js) 和 [FBXLoader](https://github.com/mrdoob/three.js/blob/r170/examples/jsm/loaders/FBXLoader.js)。[MIT 许可及版权声明](https://github.com/mrdoob/three.js/blob/r170/LICENSE) 已保留在工作台 HTML 中。

## 界面与交互参考

侧边调节栏的分组、边缘标签和收展方式参考了 HandRef 本地版。HandRef 原作者为 **moayuisuda**，可访问 [HandRef 原站](https://handref.top/) 或 [GitHub 仓库](https://github.com/moayuisuda/handref)。

以上素材许可分别适用于对应资源。用户自行导入的模型、贴图和参考图沿用各自的授权条件。
