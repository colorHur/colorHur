# 你好，我是华腾 👋

哈尔滨工业大学 · 2029 届硕士研究生 · 寻找**具身智能算法与部署实习**

我在 Franka FR3 真机上部署 π0.5，在 Panda 仿真中研究机械臂如何从掉件和空抓中恢复。我关注模型推理和机器人执行之间的时间差，尤其是传感器反馈改变时，如何及时调整下一步动作。

[机械臂故障恢复与技能微调](https://github.com/colorHur/panda-rua-lab) · [π0.5 真机部署](https://github.com/colorHur/fr3-pi05-deployment-lab) · [世界模型与决策](https://github.com/colorHur/world-model-lab)

## [Panda RUA Lab｜机械臂故障恢复与技能规划](https://github.com/colorHur/panda-rua-lab)

方孔件滑落后，机械臂按旧坐标重抓，又抓空了。我把抓取结果写入执行回执。控制器收到空抓回执后，作废旧抓取点，回撤让出相机视野，用连续四帧双目图像重新定位。加入[回撤与重抓](https://github.com/colorHur/panda-rua-lab/tree/main/recovery-rua)后，36 次掉件仿真中，20 秒内恢复率从 **52.8% 升至 86.1%**。

分拣时，托盘会在机械臂诊断故障的过程中继续移动。在 MuJoCo 和 robosuite 中，Qwen3-0.6B 根据空间记忆、执行回执和剩余时间选择下一步。Python 控制器用动作掩码筛选八项技能，执行前复核目标位置与指令时限。

| 技术与源码 | 解决的问题与仿真结果 |
|---|---|
| [主动诊断](https://github.com/colorHur/panda-rua-lab/tree/main/recovery-belief) | 夹爪报警后，先做 0.45 秒闭爪探测，用贝叶斯滤波更新故障概率。48 个任务中，发生空抓的比例从 **31.3% 降至 12.5%**。 |
| [LoRA 监督微调](https://github.com/colorHur/panda-rua-lab/tree/main/recovery-7j/apprentice) | 用规划器的 937 条决策微调末层 Q/V 和八技能输出头。在相同的 48 个故障起点上对比冻结模型与微调模型，按时交付率从 **6.3% 升至 41.7%**。 |
| [首步策略优化](https://github.com/colorHur/panda-rua-lab/tree/main/recovery-7j/reward) | 从 528 个起点采集 2,112 条分支轨迹，固定后续规划器，用任务回报优化首步。另测 144 个起点，监督模型、REINFORCE 和固定先扫描分别按时完成 73、80 和 85 次。 |
| [CUDA Graph 推理](https://github.com/colorHur/panda-rua-lab/tree/main/recovery-7j/graph_runner) | 用常驻线程和有界队列调度推理，按 20 种输入长度重放计算图。技能选择延迟中位数从 **90.08 ms 降至 18.39 ms**，P95 从 **119.91 ms 降至 31.77 ms**。 |

**推理提速后，机械臂还需要多久才能完成抓取和搬运？** 在 72 个故障起点上，提速前后按时交付均为 31 次。逐一对照发现，原本会求助的 12 次任务收到了及时返回的指令，最终却迟到。这个发现促成了[下发动作前的完工时间检查](https://github.com/colorHur/panda-rua-lab/blob/main/recovery-7j/README.md#time)。

[装配视频](https://github.com/colorHur/panda-rua-lab/blob/main/panda-assembly/media/assembly.mp4) · [技能接口](https://github.com/colorHur/panda-rua-lab/blob/main/recovery-rua/skills.py) · [多步规划](https://github.com/colorHur/panda-rua-lab/tree/main/recovery-composer) · [异步推理](https://github.com/colorHur/panda-rua-lab/tree/main/recovery-rtc) · [自适应复测](https://github.com/colorHur/panda-rua-lab/tree/main/recovery-adaptive) · [六组实验复算](https://github.com/colorHur/panda-rua-lab/tree/main/recovery-7j/paired)

## [Franka FR3 × π0.5](https://github.com/colorHur/fr3-pi05-deployment-lab)

用 Quest 3 采集遥操作示教，通过 ROS 2 对齐相机图像与机械臂状态，构建 LeRobot v3 数据集。用 OpenPI 微调 π0.5 后，将模型预测的位姿增量转换为末端目标位姿，在 FR3 上以 **24 Hz** 下发位姿和夹爪指令。

[真机遥操作视频](https://github.com/colorHur/fr3-pi05-deployment-lab/blob/main/media/quest-teleop.mp4) · [部署架构](https://github.com/colorHur/fr3-pi05-deployment-lab/blob/main/architecture.md) · [跨视频实验](https://github.com/colorHur/fr3-pi05-deployment-lab/tree/main/experiments/pi05/response_transfer) · [中文原理讲义](https://github.com/colorHur/fr3-pi05-deployment-lab/blob/main/experiments/pi05/response_transfer/study/讲义.md)

**离线评测**中，蒸馏实验使用单目视频与固定机器人状态，比较两步学生与十步教师的动作误差。部署实验分别测量动作采样耗时和指令分发间隔。

| 问题 | 实验结果 |
|---|---|
| [两步采样能否拟合十步教师？](https://github.com/colorHur/fr3-pi05-deployment-lab/tree/main/experiments/pi05/visual_trajectory) | 冻结主干，分两段拟合速度读出头。在 48 个留出帧上，相对原生两步，动作 MSE 降低 **75.8%**。 |
| [换一段视频，视觉差分还有效吗？](https://github.com/colorHur/fr3-pi05-deployment-lab/blob/main/experiments/pi05/response_transfer/README.md) | 两段实拍互换训练与测试，汇总 10 个训练种子。相对逐点蒸馏，Quest → Pen 和 Pen → Quest 的动作 MSE 分别降低 **7.46%** 和 **3.47%**。 |
| [动作生成能加快多少？](https://github.com/colorHur/fr3-pi05-deployment-lab/blob/main/experiments/pi05/visual_trajectory/results/replay.json) | KV 缓存就绪后，两组均用 CUDA Graph 重放，动作采样 P50 从十步的 **64.39 ms** 降至两步的 **12.50 ms**。 |
| [推理期间如何保持动作连续？](https://github.com/colorHur/fr3-pi05-deployment-lab/blob/main/experiments/README.md) | 在 450 ms 固定延迟、32 步动作块的测试中，将首次预取从队列剩 5 步提前到剩 15 步后，最大分发间隔的中位数从 **250 ms** 降至 **42 ms**。 |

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
