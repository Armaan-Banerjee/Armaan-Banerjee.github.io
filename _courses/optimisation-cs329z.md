---
title: "Optimisation: CS329Z"
date: 2026-12-07
---

[Lecture video](https://www.youtube.com/watch?v=e_m99aR7_3Q)

## Prompt optimisation

- Few-shot prompting gives the model a few examples of a task in addition to its description, without updating its weights. For translation, for example, provide a few correct translations.
- [Fantastically Ordered Prompts and Where to Find Them](https://arxiv.org/abs/2104.08786) tries many orderings of prompts on the training set and measures how the order changes labels on a probing set.

![Diagram of prompt-ordering experiments and the global and local entropy formulas]({{ '/assets/courses/optimisation-cs329z/figure-01.png' | relative_url }})

![High versus low global entropy illustrated with predicted labels on a probing set]({{ '/assets/courses/optimisation-cs329z/figure-02.png' | relative_url }})

- Global entropy increases when the model assigns different scores to different labels.
- Local entropy averages over outputs the log probabilities that the model generates (the logits assigned a probability by the model).

![High versus low local entropy illustrated with label log probabilities and the local entropy formula]({{ '/assets/courses/optimisation-cs329z/figure-03.png' | relative_url }})

- [STaR](https://arxiv.org/abs/2203.14465) introduces bootstrap reasoning: rejection-sample reasoning traces and fine-tune the model on them.

![STaR bootstrap reasoning loop, including rationale generation, rejection, and fine-tuning]({{ '/assets/courses/optimisation-cs329z/figure-04.png' | relative_url }})

- Other papers, such as work from DSPy, suggest keeping reasoning traces from outputs previously given to the model and putting them in the context window for the next query to improve the output.

## Reflective optimisation

- [Large Language Models as Optimizers](https://arxiv.org/abs/2309.03409) lets an LLM see past instructions and how well they performed, then asks it to write new instructions for itself.

![LLM-as-optimizer loop using past instructions and scores to write a new instruction]({{ '/assets/courses/optimisation-cs329z/figure-05.png' | relative_url }})

- [MIPROv2](https://arxiv.org/abs/2406.11695) uses bootstrap reasoning to produce demonstrations, reflects on the environment and context to propose instructions, then searches combinations of instructions and demonstrations.

![MIPROv2 pipeline: bootstrap demonstrations, propose instruction candidates, and search combinations]({{ '/assets/courses/optimisation-cs329z/figure-06.png' | relative_url }})

- [TextGrad](https://arxiv.org/abs/2406.07496) introduces feedback gradients: the LLM reflects on what can be improved in an output, then a backpropagation system sends the feedback to update the prompt.
- [GEPA](https://arxiv.org/pdf/2507.19457) updates prompts. Initially prompts enter a candidate pool and are run through the development set on different tasks. The best candidates per task are selected and stored in a filtered pool (in the example below, P2 beats P1 because P2 solves two tasks while P1 solves one).
- One prompt from this filtered pool is selected for mutation, run on the program, and given feedback; the model reflects to update the prompt. Alternatively, two candidates from the filtered pool can be merged to try to create a better prompt that solves more tasks.

![GEPA candidate pool, Pareto filtering, reflective mutation, and merging]({{ '/assets/courses/optimisation-cs329z/figure-07.png' | relative_url }})

- The candidate pool shows how prompts evolve: P1 and P2 are improved versions of P0.

![GEPA example showing successive prompt versions and scores in an evolution tree]({{ '/assets/courses/optimisation-cs329z/figure-08.png' | relative_url }})

## Weight optimisation

- Supervised fine-tuning for agents: a teacher model completes tasks and post-trains student models on those tasks, without using on-policy distillation.

![Supervised fine-tuning of an agent from successful teacher trajectories]({{ '/assets/courses/optimisation-cs329z/figure-09.png' | relative_url }})

- Reinforcement learning for agents: students complete agentic tasks and receive rewards for succeeding at the task.

![Reinforcement-learning agent loop from rollout through trajectories and rewards to updated weights]({{ '/assets/courses/optimisation-cs329z/figure-10.png' | relative_url }})

- The lecture proceeds to explain PPO, GRPO, and on-policy distillation.

## Optimisation with agents

- The [Darwin Gödel Machine](https://arxiv.org/abs/2505.22954) selects parents to self-modify in proportion to their performance and inversely in proportion to the number of their children.

![Darwin Gödel Machine selection, self-modification, and benchmark evaluation loop]({{ '/assets/courses/optimisation-cs329z/figure-11.png' | relative_url }})

- The agent modifies its own harness.

![Darwin Gödel Machine archive tree and benchmark progress across iterations]({{ '/assets/courses/optimisation-cs329z/figure-12.png' | relative_url }})

- Auto-Research: give an agent access to a repository and let it make changes and run experiments to see if they improve performance. If metrics improve, keep the changes and build further; otherwise reset. Log findings.
