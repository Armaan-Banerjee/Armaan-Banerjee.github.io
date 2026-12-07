---
title: "Multi-Agent Systems: CS329Z"
date: 2026-12-07
---

[https://www.youtube.com/watch?v=TlX_ft_PQIM](https://www.youtube.com/watch?v=TlX_ft_PQIM)

## Multi-Agent System (MAS)

- Collection of multiple agents to solve a shared task
- Concerns orchestration, communication and coordination
- Communication is about how the agents exchange information, using message formats protocols and deciding who receives which information and how. Coordination is how the agents manage work, who owns which task and which order they should be run, and manages assignments, dependencies and conflict resolution
- Advantages include parallel execution, specialisation, focused context and broader exploration
- Disadvantages include coordination overhead, information loss, conflicting actions, error propagation, engineering complexity
- Google report (towards a science of scaling agent systems [https://arxiv.org/abs/2512.08296](https://arxiv.org/abs/2512.08296)) shows that multi agent systems are not always better

  ![Figure accompanying notes on whether multi-agent systems are always better]({{ '/assets/courses/multi-agent-systems-cs329z/figure-01.png' | relative_url }})

![Figure accompanying notes on scaling multi-agent systems]({{ '/assets/courses/multi-agent-systems-cs329z/figure-02.png' | relative_url }})

## MAS orchestration

- Different types of mulit agent systems
- Independent:
  - Only coordination between agents in aggregator that reviews their work
  - Enables parallel work, but agents cannot adjust based on another's findings

    ![Figure accompanying notes on independent orchestration]({{ '/assets/courses/multi-agent-systems-cs329z/figure-03.png' | relative_url }})

- Centralised:
  - One orchestrator communicates to all agents individually
  - The orchestrator divides the work into specialised agents, when workers return, the orchestrator is in charge of what happens next
  - Can simplify coordination, but orchestrator can become bottleneck

    ![Figure accompanying notes on centralised orchestration]({{ '/assets/courses/multi-agent-systems-cs329z/figure-04.png' | relative_url }})

- Decentralised (swarm):
  - Each agent communicates with all other agents
  - Agents can spawn subagents
  - They can communicate through a shared message board or communication channels
  - Good for independent exploration

    ![Figure accompanying notes on decentralised orchestration]({{ '/assets/courses/multi-agent-systems-cs329z/figure-05.png' | relative_url }})

- Hybrid:
  - Orchestrator and limited communication allowed between peer agents
  - The orchestrator manages the overall task
  - Workers exchange information directly when coordination is required
  - It combines global oversight from orchestrator with local flexibility of the swarm but requires rules for information sharing and when each is used

    ![Figure accompanying notes on hybrid orchestration]({{ '/assets/courses/multi-agent-systems-cs329z/figure-06.png' | relative_url }})

- Dynamic multi agent architecture ([https://arxiv.org/pdf/2310.02170](https://arxiv.org/pdf/2310.02170)) proposes running several queries to determine an "agent importance score" and then assembling an optimised team of agents, so when a new query comes in it uses the optimised team
- It runs the agents in a forward pass, has other agents score it for utility, back-propagates credit to the agent that contributed that score, and select most important agents

  ![Figure accompanying notes on dynamic multi-agent architecture]({{ '/assets/courses/multi-agent-systems-cs329z/figure-07.png' | relative_url }})

## Communication

- Multi-Agent Communication as Conversations ([https://arxiv.org/abs/2308.08155](https://arxiv.org/abs/2308.08155)) proposes building agents that can be customised into specialist tasks, and then have chats to manage the task

![Figure accompanying notes on Multi-Agent Communication as Conversations]({{ '/assets/courses/multi-agent-systems-cs329z/figure-08.png' | relative_url }})

- A joint chat can represent more of a swarmish pattern, hierachical more orchestrator like
- They observed different types of conversations: sequential where agents handoff to the next team, nested where subagents communicate with managers, group chat where there is a shared context for a group, hierarchical where all subagents communicate with the orchestrator

  ![Figure accompanying notes on agent conversation patterns]({{ '/assets/courses/multi-agent-systems-cs329z/figure-09.png' | relative_url }})

- OpenAI proposes 2 ways of communicating between agents, handoff and Agent-as-tool
- Handoff can control transfers, causing the receiving agent to become active, it allows forwarding of relevant conversation history and details so that context is preserved, a specialist should still interact directly with the user
- Agent as a tool is when the caller retains control and sends a specialist a bounded request with selected context, the specialist helps on only the relevant part, and the caller continues

  ![Figure accompanying notes on handoffs and agents as tools]({{ '/assets/courses/multi-agent-systems-cs329z/figure-10.png' | relative_url }})

- MetaGPT and emergent coordination ([https://arxiv.org/abs/2308.00352](https://arxiv.org/abs/2308.00352)) talks about using message boards to control agents, the seperate agents can subscribe to a specific message board that will wake it up when a new message is posted

  ![Figure accompanying notes on MetaGPT message boards]({{ '/assets/courses/multi-agent-systems-cs329z/figure-11.png' | relative_url }})

- Google introduced teh Agent2Agent (A2A) protocol for communicating between agents. Agents get an aget card that describe their capabilities

  ![Figure accompanying notes on Agent2Agent protocol]({{ '/assets/courses/multi-agent-systems-cs329z/figure-12.png' | relative_url }})

- A client will request the server agent card and dispatch requests to the server, which creates tasks, the server will send push notifications about these tasks, and the client and server can message each other as the server works, when the task is done, the server will send the completed task artifact to the client

  ![Figure accompanying notes on Agent2Agent task dispatch]({{ '/assets/courses/multi-agent-systems-cs329z/figure-13.png' | relative_url }})

## Coordination

- Infrastructure: task ledger of tracking planning and execution progress, shared memory to recall prior experiences, worktree isolation to keep agents working on different tasks
- Patterns: Role division assigns tasks to agents, resource division partitions shared resources, negotiation discusses and agrees on a plan
- The task ledger maintains an account of work done, the agent should track the task by recording the objective, plan and questions, track the exeuctions by recording asignments, dependencies, progress and blockers, it should guide decisions based on current state and support recovery to update the plan when execution stalls
- Magentic-One ([https://arxiv.org/abs/2411.04468](https://arxiv.org/abs/2411.04468)) is an example by microsoft where the orchestrator agent maintains thet ask ledger keeping track of the plan and distributes to other agents

  ![Figure accompanying notes on Magentic-One task ledger]({{ '/assets/courses/multi-agent-systems-cs329z/figure-14.png' | relative_url }})

- G-memory introduces shared memory architecture ([https://arxiv.org/abs/2506.07398](https://arxiv.org/abs/2506.07398))

  ![Figure accompanying notes on G-memory shared memory]({{ '/assets/courses/multi-agent-systems-cs329z/figure-15.png' | relative_url }})

- Insight graph is reflections, query graph is episodic task index, interaction graph is episodic memory
- When a user has a query, it will first search the query graph and find similar queries based on cosine similarity, that user has asked in the past, then does up traversal tot he insight graph to find the insights those similar queries found and down traversal to the interaction graph to find what actions were taken on those queries

  ![Figure accompanying notes on G-memory graphs]({{ '/assets/courses/multi-agent-systems-cs329z/figure-16.png' | relative_url }})

- When a task is solved, the query is added to the query graph, and relevant insights , taken from a reflection step in the process, and actions to the insight graph and interaction graph respectively and updates the links both inside each knowledge graph and between them
- Worktree isolation aims to solve the problem where there are agents editing the same working directory, by giving each agent its own checkout and branch helps solve this, but has to merge the completed contributions and resolve conflicts

  ![Figure accompanying notes on worktree isolation]({{ '/assets/courses/multi-agent-systems-cs329z/figure-17.png' | relative_url }})

- CooperBench discusses emergent coordination patterns ([https://arxiv.org/abs/2601.13295](https://arxiv.org/abs/2601.13295)), it finds a few patterns that emerge, role division where agents agree who handles which part of a task, resource division where they avoid collisions by partitioning shared resources (eg if one agent says they will work lines 1-10 the other agent will work 10-20 so not work on same lines), and negotiation where they resolve different approaches by converging on a plan

## Failures and challenges

- Why do multi-agent systems fail ([https://arxiv.org/abs/2503.13657](https://arxiv.org/abs/2503.13657)) collected multi agent traces and organised their failures into a taxonomy and found 3 big issues, system design issues, inter-agent misalignment and task verification

  ![Figure accompanying notes on multi-agent failure taxonomy]({{ '/assets/courses/multi-agent-systems-cs329z/figure-18.png' | relative_url }})

- Reasoning-action mismatch was where the agent got the reasoning correct (Re part of ReAct) but then failed to act on it properly
- Cooperbench which ran 2 agents simultaenously with overlapping goals and saw agent coordination saw there were all 3 main reasons of failure, expectation where the agents don't account for the work done by the other agent, commitment where the agent did not do the things it promised to do, and communication where agents failed to share information

  ![Figure accompanying notes on CooperBench coordination failures]({{ '/assets/courses/multi-agent-systems-cs329z/figure-19.png' | relative_url }})

- Anthropic ([https://www.anthropic.com/research/multiagent-systems](https://www.anthropic.com/research/multiagent-systems)) ([https://arxiv.org/pdf/2510.01171](https://arxiv.org/pdf/2510.01171)) found 2 issues, conformity where agents converge onto doing similar tasks and incompatible goal where different agents work on the same project but with different goals

  ![Figure accompanying notes on Anthropic multi-agent failure findings]({{ '/assets/courses/multi-agent-systems-cs329z/figure-20.png' | relative_url }})

![Figure accompanying notes on settling by force, passivity, and truce]({{ '/assets/courses/multi-agent-systems-cs329z/figure-21.png' | relative_url }})

- In settling by force, one agent kicked the other of the virtual machine they were both on, passivity meant one agent let the other agent fully complete its goal and didn't work on it's own, settling by truce is where they compromised
