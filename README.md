# Hi, 我是华腾 👋

**哈工大 · 信息与通信工程 · 学术硕士（2026 级 · 2029 届）**

方向：**具身智能 × 世界模型** —— 可靠视界、长程误差累积、感知-通信-决策一体化
求职目标：**2029 届 AI 算法岗**（具身智能 / 世界模型）

---

## 🎯 我在做什么

- 🧠 **科研**：世界模型在什么条件下不可信 —— 把"rollout 到第几步失准"做成可测量的口径（`H*`），
  并给出它在通信受限场景下的决策含义。
- 🤖 **工程**：机器人策略学习 —— 行为克隆 vs 动作扩散的配对对照实验（Panda Lift，RGB 输入）。
- 🔧 **工具**：一套带 203 个测试和 CI 的 PyTorch 训练骨架，目标是"能被 pip 装、能被别人复跑"。
- 📖 **精读**：π0.5 / Diffusion Policy / JEPA 系列的部署链路与源码。

一句话概括：**我做的不是"训练一个模型"，而是"证明这个模型在什么条件下可以用"。**

---

## 📌 精选仓库

| 仓库 | 解决什么问题 | 证据 |
|---|---|---|
| [**world-model-lab**](https://github.com/colorHur/world-model-lab) | 学出来的世界模型 rollout 到第几步开始不可信；`H*` 能不能直接当通信发送周期（结论：不能，会过度通信 2.4 倍） | 76 个实验脚本 · 105 张结果图 · X1–X45 编号实验 · 13 条带口径的结论 · 全程 CPU 可跑 |
| [**robot-diffusion-policy-lab**](https://github.com/colorHur/robot-diffusion-policy-lab) | 动作扩散真的比行为克隆强吗？三维视觉输入下的配对对照，并如实报告"差值不显著" | 3 个训练种子 × 100 个任务 · BC 97.67% vs 扩散 98.78%，差值 95% 区间跨 0 |
| [**pytorch-training-template**](https://github.com/colorHur/pytorch-training-template) | 一个能直接拿来跑新任务的训练骨架：配置、日志、断点续训、测试 | 203 个测试 · GitHub Actions CI · `pyproject.toml` |
| [**fr3-pi05-deployment-lab**](https://github.com/colorHur/fr3-pi05-deployment-lab) | FR3 + π0.5 部署链路复现：示教采集 → 数据转换 → 策略服务 → 动作执行 | 架构文档 · 逐节复现教程 · 离线实验记录 |

> 方法论：**先证明基线有效，再比较优劣。** 上面两个实验仓库里的"不显著""不可直接比较""尚未连真机"都是主动写出来的 —— 结论只在口径内成立。

其他仓库：[diffusion-lora-lab](https://github.com/colorHur/diffusion-lora-lab)（SD 1.5 时代的 LoRA 微调实验，保留作对照；当前主流已转向 DiT + Flow Matching）

---

## 🛠 技术栈

**主语言**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

**深度学习**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![Diffusers](https://img.shields.io/badge/Diffusers-7C3AED?style=for-the-badge&logo=github&logoColor=white)

**技能关键词**

`World Model` · `扩散策略 / Flow Matching` · `行为克隆` · `表征学习` · `模型评测` · `PyTorch`

**工程工具**

`Git` · `Linux（云上实例日常）` · `Docker（学习中，尚未独立构建镜像）` · `FastAPI`

---

## 📊 提交节奏

![GitHub Streak](https://github-readme-streak-stats.herokuapp.com/?user=colorHur)

每周提交 ≥ 5 次，不连续两天停 —— 这是我给自己定的过程指标，公开在这里，便于自查。

---

## 🔥 当前阶段

**已交付**

- [x] `world-model-lab`：13 条结论 + 35 次自证伪，README 重排为对外首页（完整版归档不删）
- [x] `robot-diffusion-policy-lab`：三维视觉阶段完成训练、独立测试与归档验收
- [x] `pytorch-training-template`：203 个测试 + CI 跑通
- [x] `fr3-pi05-deployment-lab`：π0.5 部署链路文档化（未连真机，已在仓库内标注）

**进行中**

- [ ] `world-model-lab` 接入外部基线（DreamerV3 / TD-MPC2），把"自建玩具模型"换成"能对外比较的模型"
- [ ] Docker 最小闭环：为 training-template 写多阶段 Dockerfile 并推到 Docker Hub
- [ ] 具身世界模型长程误差累积的对照实验（对接 RxBrain 一类开源基座）

**下一步**

- [ ] 论文：P3 方向草稿推进到可投状态
- [ ] 一段具身方向的日常实习

---

## 📫 联系我

- 💬 欢迎通过 GitHub 私信或 Issues 交流

---

*每个仓库、每条结论，都带口径。*
