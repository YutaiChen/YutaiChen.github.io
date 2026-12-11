# 陈钰太 · Yutai Chen

**用光纤和图像，让机器人感知接触力。**

[个人主页](https://yutaichen.github.io/) · [GitHub](https://github.com/YutaiChen) · [噪声标签学习项目](https://github.com/YutaiChen/noisy-label-learning)

我是陈钰太，南方科技大学电子信息硕士研究生，与深圳理工大学联合培养。我的研究从一个测量问题出发：当机器人接触物体时，能否仅凭柔性皮肤的形变图像，估计它受到的三轴接触力？

## 从一次接触到三个力分量

| 环节 | 我的工作 |
| :--- | :--- |
| **传感器设计** | 用光纤传像束读取柔性皮肤的形变，让相机与触觉感知端分开布置。 |
| **自动化标定** | 用机械臂施加法向按压与切向剪切，同步记录触觉图像和参考力。 |
| **三轴力估计** | 用带注意力机制的 ResNet50 从图像回归接触力，并在多通道监测软件中实时显示。 |

在 **13,232 组独立测试样本**上，三个力分量的均方根误差（RMSE）分别为 **0.140、0.100、0.639 N**，各轴 R² 均超过 0.96。

## 项目选读

- **[光纤视触觉感知](https://yutaichen.github.io/#work)** · 从柔性皮肤、光纤远端成像和自动化标定，到实时三维力监测。
- **[自动驾驶场景生成](https://yutaichen.github.io/#work)** · 用 7,000 组驾驶场景图文样本微调 Stable Diffusion v1.5，比较 LoRA 微调前后的生成质量。
- **[噪声标签学习](https://github.com/YutaiChen/noisy-label-learning)** · 在团队课设中负责分组验证、独立评估与系统集成。仓库提供合成数据示例，可本地运行完整流程。

## 关于这个网站

这是我的个人研究主页，收录了[学习与实习经历](https://yutaichen.github.io/#path)、[论文与知识产权](https://yutaichen.github.io/#papers)和[常用工具](https://yutaichen.github.io/#skills)。

网页的文字、样式和图表都在 [`index.html`](./index.html) 中。下载后用浏览器打开即可预览；修改个人介绍或项目经历，也可以从这个文件开始。
