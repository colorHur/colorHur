# 你好，我是华腾 👋

哈尔滨工业大学 · 2029 届硕士研究生 · 寻找**具身智能算法与部署实习**

我在 Franka FR3 真机上部署视觉语言动作模型，在 Panda 仿真中研究机器人如何从操作失败中恢复。两个项目都关注执行中的反馈。模型还在推理时，机械臂怎样保持动作连续？夹爪抓空后，机器人又该根据什么改变计划？

[机械臂技能规划与恢复](https://github.com/colorHur/robot-diffusion-policy-lab) · [π0.5 真机部署](https://github.com/colorHur/fr3-pi05-deployment-lab) · [世界模型与决策](https://github.com/colorHur/world-model-lab)

## [Panda RUA Lab｜技能规划与故障恢复](https://github.com/colorHur/robot-diffusion-policy-lab)

在 MuJoCo 和 robosuite 中，我用 Python 把抓取、侧推、重试和停止封装成四个技能。方孔件掉落时，Qwen3-0.6B 根据工件位置、上一动作和执行回执选择技能。控制器检查定位是否过期、路径是否可行，再执行动作。

| 机器人遇到的问题 | 我做的改动与仿真结果 |
|---|---|
| [第一次重抓又抓空了](https://github.com/colorHur/robot-diffusion-policy-lab/tree/main/recovery-rua) | 作废旧抓取点，让机械臂回撤，用连续四帧双目图像重新定位。36 次掉件中，20 秒内恢复率从 **52.8% 升至 86.1%**。换成具备同样技能的固定规则也达到 86.1%。 |
| [工具选择结果来得太晚](https://github.com/colorHur/robot-diffusion-policy-lab/tree/main/recovery-rtc) | 将技能推理与回撤并行，执行前过滤过期指令。请求延迟下限为 600 ms 时，24 次掉件的恢复率从 **41.7% 升至 79.2%**。 |
| [分拣时夹爪报警，是否值得重抓？](https://github.com/colorHur/robot-diffusion-policy-lab/tree/main/recovery-belief) | 用 0.45 秒闭爪探测和贝叶斯滤波更新故障概率，再选择重抓、复位或求助。48 个任务中，发生空抓的任务占比从 **31.3% 降至 12.5%**，两组均按时完成 23 个任务。 |

[装配演示](https://github.com/colorHur/robot-diffusion-policy-lab/blob/main/panda-assembly/media/assembly.mp4) · [技能接口](https://github.com/colorHur/robot-diffusion-policy-lab/blob/main/recovery-rua/skills.py) · [多步规划](https://github.com/colorHur/robot-diffusion-policy-lab/tree/main/recovery-composer) · [自适应复测](https://github.com/colorHur/robot-diffusion-policy-lab/tree/main/recovery-adaptive)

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
| [世界模型的可靠预测视界](https://github.com/colorHur/world-model-lab) | 研究多步预测误差如何影响通信决策。同一 Pendulum 模型，逐步误差约在第 43 步越过阈值，累积统计约在第 65 步越过阈值。 |
| [PyTorch 训练模板](https://github.com/colorHur/pytorch-training-template) | 实现混合精度、梯度累积与断点续训，测量不同优化方法对显存峰值的影响。 |
| [Diffusion LoRA](https://github.com/colorHur/diffusion-lora-lab) | 记录 Stable Diffusion 1.5 的低秩微调实验。 |

## 技术栈

- **模型与训练**　Python、PyTorch、Transformers、Diffusers、Flow Matching、Diffusion Policy、策略蒸馏
- **智能体与规划**　Qwen3、语法约束解码、技能调用、空间记忆、贝叶斯滤波、在线重规划
- **机器人与仿真**　ROS 2、OpenPI、LeRobot、MuJoCo、robosuite、Gymnasium
- **部署与推理**　CUDA Graph、KV Cache、BF16、异步动作调度、Linux、Git

欢迎在对应项目的 Issues 中交流实验复现、机器人部署、故障恢复和世界模型评测。
