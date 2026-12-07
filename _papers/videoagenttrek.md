---
title: "VideoAgentTrek: Computer Use Pretraining from Unlabeled Videos"
date: 2026-12-07
authors: "Dunjie Lu, Yiheng Xu, Junli Wang, Haoyuan Wu, Xinyuan Wang, Zekun Wang, Junlin Yang, Hongjin Su, Jixuan Chen, Junda Chen, Yuchen Mao, Jingren Zhou, Junyang Lin, Binyuan Hui, Tao Yu"
paper_url: "https://arxiv.org/pdf/2510.19488v1"
---

## Abstract

- Training computer-use agents requires a lot of GUI interaction data, and manually annotating action trajectories is expensive. VideoAgentTrek extracts training data from publicly available videos without manual annotation. Raw videos show demonstrations but do not explicitly label actions. Its Video2Action inverse dynamics module detects GUI actions and their times using a video grounding model, then recognizes action content such as click coordinates and typed text.

## Introduction

- Agents remain bottlenecked by data availability.
- Training them with existing data requires recording GUI interactions, screenshots, and exact action parameters such as click coordinates and typed strings.
- Many video tutorials exist, but lack structured action labels: cursor movements are visible but not tracked as data, typed text may not be extracted, and action timing must be inferred from the video rather than read from explicit annotations.
- Video2Action has two stages: an action event detection model identifies when actions occur (for example, a click between 1.5 and 2.0 seconds), and an action-content recognizer identifies parameters such as pointer coordinates.
- The authors use continued pretraining on trajectories mined from 39,000 YouTube videos to learn GUI patterns, followed by supervised fine-tuning (SFT) on a curated dataset for task-specific performance.

![VideoAgentTrek pipeline: collecting and filtering tutorial videos, inferring trajectories with Video2Action, and training an agent]({{ '/assets/papers/videoagenttrek/figure-1.png' | relative_url }})

## VideoAgentTrek

- Each trajectory step has four parts: a representative screenshot `I_k`, an inner monologue `r_k`, an action type `a_k` such as click, and action content `π_k` such as click coordinates.
- To collect data, the authors crawled tutorial videos and screened for segments containing GUI interactions. They started with search terms such as “excel tutorial” and other how-to queries, then expanded to entire how-to channels where appropriate. They tagged the videos and obtained 55,000 candidates. They also developed ScreenFilter, a cursor-detection model that tracks the cursor.

![Distribution of collected videos across OS, professional, daily, office, and workflow categories]({{ '/assets/papers/videoagenttrek/figure-2.png' | relative_url }})

- Video2Action generates ReAct tuples by detecting GUI events such as clicks and typing in the videos and inferring their parameters from changes in the pixels. It uses Qwen2.5-VL as its base model, with the OpenCUA annotation tool and SFT for this task. The authors also generate a short inner monologue before each action, such as “type query into the search box for results.” They use GPT-5 with a prompt containing the detected action type and parameters, the screen states before and after, and the transcript from the minute before the action.

![Action-content recognition task: predicting click coordinates or typed content from a detected action segment]({{ '/assets/papers/videoagenttrek/figure-3.png' | relative_url }})

- The agent is trained in two stages on data from 39,000 videos, yielding 1.52 million ReAct steps; the notes describe the videos as having about 39 steps each.

## Analysis and conclusion

- VideoAgentTrek provides longer trajectories than previous attempts.
- The notes report 15.8% on OSWorld-Verified and 69.3% on AgentNetBench. The paper identifies these as task success rate and step accuracy, respectively.
