---
title: "AREX-2: Advancing Self-Improving Agents through Long-Horizon Reflective Tasks"
date: 2026-12-07
authors: "Hongjin Qian, Chaofan Li, Kun Luo, Wenqing Wei, Jianlyu Chen, Shuqi Lu, Yuyang Hu, Hongwang Xiao, Hui Wang, Chaozhuo Li, Qiwei Ye, Zhicheng Dou, Defu Lian, Zheng Liu"
paper_url: "https://arxiv.org/pdf/2609.38288v1"
---

## Abstract

- The paper defines an agent's self-improving capability as the ability to refine a solution at test time.
- It identifies two capabilities: reflection, which produces a better solution than the current one, and long-horizon execution, which keeps iteration effective over many rounds.
- The authors propose that these capabilities can be learned and are domain-agnostic.
- Their agent, built on Qwen3.8-27B, achieves strong results on benchmarks.

## Introduction

- Hard problems often require a loop of trying, measuring, and revising; one pass through this loop is a round.
- Normally the harness decides when to retry and what to keep, while the model produces one attempt at a time. The paper tries to move this loop inside the model.
- Reflection uses the current solution and feedback to improve it; long-horizon execution sustains this process across rounds.
- The authors explore whether long-horizon reflection is a meta-skill rather than something tied to a particular domain, such as mathematics or machine learning.
- To construct training data, a teacher model sources material and devises a task and scoring function. The agent works on the task over many rounds; trajectories (complete sequences of steps taken to solve a task) with high final scores are kept, including trajectories containing failed runs and abandoned approaches so the model can learn to continue after setbacks.

![Figure 1 from the paper: constructing environments and multi-round trajectories to train a self-improving model]({{ '/assets/papers/arex-2/figure-1.png' | relative_url }})

- The policy is trained by imitation on trajectories that exhibit the desired behaviours.

## Constructing trajectories

- **More rounds:** The agent receives a budget of rounds and tool calls much larger than a single attempt needs. It learns to establish a baseline in early rounds and use later rounds for revisions.
- **Operational knowledge:** Knowledge of the environment and the optimisations permitted by a problem's constraints is not supplied in the task statement; it is acquired through investigation. Those investigative actions remain in the trajectory so the model can learn from them.
- **Feedback in the loop:** Each round ends with a submitted response. The agent sees its score and the environment's report, reflects on the result against its expectations, keeps or reverts changes, and forms hypotheses.
