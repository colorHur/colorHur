# 你好，我是华腾 👋

哈尔滨工业大学 · 2029 届硕士研究生 · 寻找**具身智能算法与部署实习**

我在 Franka FR3 上做视觉语言动作模型（VLA）部署，也研究扩散策略与世界模型。最近关注一个具体问题：当策略推理跨过多个控制周期时，怎样让机器人持续收到动作，同时保留模型对图像和指令变化的响应？

## [Franka FR3 × π0.5](https://github.com/colorHur/fr3-pi05-deployment-lab)

用 Quest 3 采集示教，经 ROS 2 和 LeRobot v3 接入 OpenPI。FR3 上层控制以 **24 Hz** 分发目标，每个周期约 41.67 ms。

[真机遥操作视频](https://github.com/colorHur/fr3-pi05-deployment-lab/blob/main/media/quest-teleop.mp4) · [部署架构](https://github.com/colorHur/fr3-pi05-deployment-lab/blob/main/architecture.md) · [跨视频实验](https://github.com/colorHur/fr3-pi05-deployment-lab/tree/main/experiments/pi05/response_transfer) · [中文原理讲义](https://github.com/colorHur/fr3-pi05-deployment-lab/blob/main/experiments/pi05/response_transfer/study/讲义.md)

| 问题 | 实验结果 |
|---|---|
| [两步采样能否拟合十步教师？](https://github.com/colorHur/fr3-pi05-deployment-lab/tree/main/experiments/pi05/visual_trajectory) | 冻结主干，分两段拟合速度读出头。在 48 个留出帧上，相对原生两步，动作 MSE 降低 **75.8%**。 |
| [换一段视频，视觉差分还有效吗？](https://github.com/colorHur/fr3-pi05-deployment-lab/blob/main/experiments/pi05/response_transfer/README.md) | 两段实拍互换训练与测试，汇总 10 个训练种子。相对逐点蒸馏，Quest → Pen 和 Pen → Quest 的动作 MSE 分别降低 **7.46%** 和 **3.47%**。 |
| [动作生成能加快多少？](https://github.com/colorHur/fr3-pi05-deployment-lab/blob/main/experiments/pi05/visual_trajectory/results/replay.json) | KV 缓存就绪后，同用 CUDA Graph 重放，动作采样 P50 从十步的 **64.39 ms** 降至两步的 **12.50 ms**。 |
| [推理期间如何保持动作连续？](https://github.com/colorHur/fr3-pi05-deployment-lab/blob/main/experiments/README.md) | 在 450 ms 固定延迟、32 步动作块的离线测试中，调整预取时机后，最大分发间隔的中位数从 **250 ms** 降至 **42 ms**。 |

真机视频展示遥操作示教。蒸馏实验使用公开基座、单目视频与固定状态，衡量学生和教师的一致性。两步学生的实机任务成功率与端到端时延仍待测量。

## 其他项目

| 项目 | 我做了什么 |
|---|---|
| [Panda 视觉抓取与精密装配](https://github.com/colorHur/robot-diffusion-policy-lab) | 从 12 条示范学习方孔装配。MuJoCo 中 16 组新组合工况下，扩散策略通过 16 组，动作块行为克隆通过 14 组。 |
| [世界模型的可靠预测视界](https://github.com/colorHur/world-model-lab) | 研究多步预测误差如何影响通信决策。同一 Pendulum 模型，逐步误差约在第 43 步越过阈值，累积统计约在第 65 步越过阈值。 |
| [PyTorch 训练模板](https://github.com/colorHur/pytorch-training-template) | 实现混合精度、梯度累积与断点续训，测量不同优化方法对显存峰值的影响。 |
| [Diffusion LoRA](https://github.com/colorHur/diffusion-lora-lab) | 记录 Stable Diffusion 1.5 的低秩微调实验。 |

## 技术栈

- **模型与训练**　Python、PyTorch、Transformers、Diffusers、Flow Matching、策略蒸馏
- **机器人与仿真**　ROS 2、OpenPI、LeRobot、MuJoCo、robosuite、Gymnasium
- **部署与推理**　CUDA Graph、KV Cache、BF16、异步动作调度、Linux、Git

欢迎在对应项目的 Issues 中交流实验复现、机器人部署和世界模型评测。
