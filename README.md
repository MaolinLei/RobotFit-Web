# RobotFit Web

**[打开工作台 · Open RobotFit](https://maolinlei.github.io/RobotFit-Web/)**　 [机器人库 · 102 models](https://maolinlei.github.io/RobotFit-Web/?library=1)　 [CONCERT 长臂 · Long arm](https://maolinlei.github.io/RobotFit-Web/?robot=concert_long&shape=box)

Build and inspect robot collision models in your browser. Import a URDF with its meshes, move joints, compare collision primitives with the original mesh, and export a new URDF package. No installation or sign-in required.

## 快速开始

1. 打开左上角的机器人库，选择样本。使用自己的模型时，点「目录」选择包含 URDF 和网格文件的文件夹，也可以打开 ZIP。支持 STL、OBJ 和静态 DAE。
2. 选择连杆和几何类型，点「生成包围体」。拖动关节滑块，检查不同姿态下的自碰撞。
3. 用「网格复核」检查碰撞是否也出现在原始网格上。对误报可尝试「自动细分误报」，再比较误报率、漏报率和基元数量。
4. 点「导出 URDF」保存 ZIP。导出保留关节定义和零位，刷新页面前请保存修改。

模型计算在本机浏览器内完成。首次计算需要加载运行环境。内置样本用于几何与运动学演示，部分样本省略了动力学信息。有限姿态的采样结果不能保证整条运动轨迹无碰撞。

[模型来源与许可 · Model credits and licenses](https://maolinlei.github.io/RobotFit-Web/models.html) · [网页版发布包 · Web release](https://github.com/MaolinLei/RobotFit-Web/releases/latest)
