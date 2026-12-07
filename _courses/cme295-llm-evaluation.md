---
title: "CME295: LLM evaluation"
date: 2026-12-07
---

## pass@k

- We want to sample k outputs from a total of n outputs the LLM has given
- the number of correct outputs is c, and so number of incorrect outputs is n - c
- The number of ways to sample k from n outputs is N C K (C is choose function)
- The number of ways to sample k outputs such that all are incorrect are (n - c) C k
- Therefore probability all k are incorrect is ((n - c) C k) / (n C k)
- Probability all at least one output is correct (what pass@k measures) is 1 - ((n - c) C k) / (n C k)

## LLM as a judge

![LLM-as-a-judge example with model response, criteria and prompt as inputs, and rationale and pass score as outputs]({{ '/assets/courses/cme295-llm-evaluation/figure-01.png' | relative_url }})

- No need for a reference of what a human would do / correct answer
- Natively accounts for linguistic variations
- Flexible to different tasks
- Can give rationales to debug answer
- Previously manually inputted the prompt, nowadays, use an annotated dataset to build a baseline using the initial prompt and then "hillclimb" the prompt by trying a new prompt based on the previous's output and rerun evaluation

  ![Tune LLM-as-a-Judge by building an annotated dataset, establishing a baseline and hillclimbing the prompt]({{ '/assets/courses/cme295-llm-evaluation/figure-02.png' | relative_url }})

- Best practices:
  - Binary scale over more granular ones eg pass or fail
  - Write rationale before outputting score, allowing it to use the rationale for the score
  - Mitigate biases (model may be inclined to pick first position, or may prefer overly long responses etc)
  - Calibrate with human judgements
  - Make it reproducible (keep temperature same)
- RLCD like JEV may be helpful too for this task

## Agent evaluation

- Tool prediction error: LLM does not use tool:
  - Could be caused by tool router error so retrain tool router
  - Model doesn't know how to use tool, so SFT the model or adjust the prompt
- Hallucinates tool:
  - Uses tool that doesn't exist
  - Model may be too weak
  - API naming may not be logical so revamp the API
  - Instructions may be unclear, so adjust the prompt
- Uses another available tool:
  - Tool router error so retrain tool router
  - Model delibratley chose the incorrect tool so SFT the model or adjust prompt
- LLM doesn't give the right arguments to the tool (eg function requiring 3 arguments but only give 2)
  - Argument could not be infered so introduce helper tool
  - Model doesn't know how to use tool so SFT the model or adjust the prompt
- Tool returns wrong response or error:
  - Tool returns an incorrect value or errors instead of returning a value
  - Tool needs to be fixed
- Tool doesn't return anything
  - Final response is often hallucinated in that case
  - Usually a bug in tool implementation
- Final response doesn't convey the tool's response:
  - Model lacks ability to recognise information in response
  - Tool response spams the context window, becomes context engineering problem, so trim information returned
  - Tool response may not convey information meaningfully, so make tool output format descriptive

## Benchmarks

- [https://artificialanalysis.ai/](https://artificialanalysis.ai/) artificial analysis ranks models by performance acrosss 4 domains, general, knowledge (white collar jobs like law), coding and science ranked equally 25% each. Each domain has multiple benchmarks which are weighted

  ![Artificial Analysis Intelligence Index methodology: four domains and their weighted benchmarks]({{ '/assets/courses/cme295-llm-evaluation/figure-03.png' | relative_url }})

- AA-Omniscience:
  - Ensures model carries general knowledge about the world
  - 6000 questions across 42 topics in 6 domains

    ![AA-Omniscience topic distribution across business, humanities, science, health, law and software engineering]({{ '/assets/courses/cme295-llm-evaluation/figure-04.png' | relative_url }})

  - The goal is to predict a fact that should be known in these fields
  - No tools are allowed, each question has a short defined answer
  - Incorrect answers are penalised
- AA-Briefcase:
  - Measures ability to do white collar work
  - 4 private long running scenarios on data science, product management, banking operations, heavy-industry strategy, and 1 public scenario consulting for private-equity firm in US
  - Often evaluated using LLM as a judge, and given many source and noise (like contradictions) to simulate real life, no internet access and up to 500 turns allowed
  - Pairwise situations are used in scenarios where it is hard to get a verifiable answer, like quality of presentation
- Terminal-Bench:
  - 66 tasks across software, science, ml, hardware, etc
  - Agent is given the prompt, docker and tests, 8 hours and access to the internet
  - Heuristic checks answers
- Terminal-Bench-Science:
  - 70 tasks given in a terminal-bench style

    ![Terminal-Bench-Science covers 70 tasks across life, physical, earth, mathematical and engineering sciences]({{ '/assets/courses/cme295-llm-evaluation/figure-05.png' | relative_url }})

  - Same conditions as terminal-bench
