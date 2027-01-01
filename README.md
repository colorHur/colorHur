# 你好，我是华腾 👋

哈尔滨工业大学 · 2029 届硕士研究生 · 寻找**具身智能算法与部署实习**

我在 Franka FR3 真机上部署视觉语言动作模型，也在 Panda 仿真中研究机器人出错后怎么继续操作。两个项目里，我最关心的是同一个问题。**模型给出动作时，机械臂还来得及完成任务吗？**

[机器人故障恢复与策略微调](https://github.com/colorHur/panda-rua-lab) · [π0.5 真机部署](https://github.com/colorHur/fr3-pi05-deployment-lab) · [世界模型与决策](https://github.com/colorHur/world-model-lab)

## [Panda RUA Lab｜从抓空一次到重新规划](https://github.com/colorHur/panda-rua-lab)

方孔件滑落后，机械臂按旧坐标重抓，又抓空了。我把这次失败写进执行回执，让控制器作废旧抓取点、回撤让出视野，用连续四帧双目图像重新定位。36 次掉件仿真中，20 秒内恢复率从 **52.8% 升到 86.1%**。换成能调用相同技能的固定规则，也能恢复 31 次。这个对照把收益定位到了[重抓机制](https://github.com/colorHur/panda-rua-lab/tree/main/recovery-rua)。

**移动托盘多了一道难题。** 夹爪报警后，扫描、复位和重抓都要花时间。MuJoCo 和 robosuite 负责仿真，Qwen3-0.6B 根据空间记忆、执行回执和剩余时间选择技能，Python 控制器过滤失效指令。

| 问题与源码 | 实验怎么做，结果如何 |
|---|---|
| [值得先测一下夹爪吗？](https://github.com/colorHur/panda-rua-lab/tree/main/recovery-belief) | 用 0.45 秒闭爪探测更新贝叶斯故障概率。48 个任务中，出现空抓的占比从 **31.3% 降至 12.5%**。 |
| [能从规划器学到什么？](https://github.com/colorHur/panda-rua-lab/tree/main/recovery-7j/apprentice) | 用 937 条决策对末层 Q/V 和八技能输出头做 LoRA 微调。48 个故障起点共用超时回退规则，按时交付率从冻结模型的 **6.3% 升至 41.7%**。同场手写规则为 52.1%。 |
| [换个起手动作会怎样？](https://github.com/colorHur/panda-rua-lab/tree/main/recovery-7j/reward) | 固定后续规划器，从 528 个起点采集 2,112 条分支轨迹，用整次任务的回报优化首步。另测 144 个起点，监督模型按时完成 73 次，REINFORCE 完成 80 次，固定先扫描完成 85 次。 |
| [推理更快，为什么交付率没变？](https://github.com/colorHur/panda-rua-lab/tree/main/recovery-7j/graph_runner) | 按输入长度重放 CUDA Graph，技能提议延迟 P50 从 **90.08 ms 降至 18.39 ms**。逐一核对 72 个起点，12 次求助变成迟到，两组按时完成的仍是相同的 31 次。 |

[装配视频](https://github.com/colorHur/panda-rua-lab/blob/main/panda-assembly/media/assembly.mp4) · [技能接口](https://github.com/colorHur/panda-rua-lab/blob/main/recovery-rua/skills.py) · [多步规划](https://github.com/colorHur/panda-rua-lab/tree/main/recovery-composer) · [异步推理](https://github.com/colorHur/panda-rua-lab/tree/main/recovery-rtc) · [自适应复测](https://github.com/colorHur/panda-rua-lab/tree/main/recovery-adaptive) · [六组实验复算](https://github.com/colorHur/panda-rua-lab/tree/main/recovery-7j/paired)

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

## 项目技术栈

- **训练与决策**　PyTorch、Transformers、Flow Matching、Diffusion Policy、LoRA、SFT、策略蒸馏、REINFORCE
- **智能体与规划**　Qwen3、约束解码、技能调用、动作掩码、空间记忆、贝叶斯滤波、在线重规划
- **机器人与仿真**　ROS 2、OpenPI、LeRobot、MuJoCo、robosuite、LIBERO
- **工程与推理**　Python、C++、Linux、Git、CUDA Graph、KV Cache、BF16、异步动作调度

欢迎在项目的 Issues 中交流实验复现与机器人部署。
