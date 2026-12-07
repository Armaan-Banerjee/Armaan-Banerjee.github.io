---
title: "CS329Z Agent Memory"
date: 2026-12-07
---

Notes from [CS329Z lecture 7](https://www.youtube.com/watch?v=qh5tP6PBZ6U).

Memory is important for storing information across sessions and combatting limited context windows.

## Parametric memory

- Built into model weights
- Semantic: pre-trained knowledge
- Procedural: instruction following
- Cannot be episodic memory
- Can be fine-tuned to add more knowledge or skills

## Context memory

- Added to the model context
- Semantic: retrieved facts
- Procedural: retrieved skills
- Episodic: retrieved conversations
- Managed by a context manager to get the appropriate memory

Works in coordination with RAG.

LangChain includes a memory filesystem, where every memory is a file and can be interacted with using normal Unix tools like `grep` and `ls`; this also adds a hierarchy.

Some examples, such as Zep, build a knowledge graph of everything the model has learned, model it as a graph, and use GraphRAG for retrieval.

## Patterns

- Learning procedures from experience: recall past successful trajectories
- Tiered memory hierarchy: organise long-term and short-term memory
- Reflective memory consolidation: reflect on memories before storing them
- Memory maintenance: clean up, remove, or update old memories

![Recap table comparing four agent-memory patterns by what they store, when they write and read, and their tradeoffs]({{ '/assets/courses/cs329z-agent-memory/figure-01.png' | relative_url }})

| Pattern | What it stores | When it writes | When it reads | Main tradeoff |
| --- | --- | --- | --- | --- |
| Learning Procedures from Experience | Reusable code, workflows, or procedures | After useful trajectories, or through offline induction | When a related task needs a procedure | Reuse saves effort, but procedures can become stale |
| Tiered Memory Hierarchy | Compact active information plus external detail | As information arrives and context pressure grows | Active memory continuously; external memory on demand | Smaller context requires reliable memory management |
| Reflective Memory Consolidation | Lessons and higher-level inferences from experience | After feedback or accumulated observations | During relevant reasoning and planning | Abstraction improves reuse but can introduce unsupported conclusions |
| Memory Maintenance | Revised facts, links, indexes, and prepared representations | On new evidence, during insertion, or in background work | Through the maintained store | Better organization requires compute and can lose information |

## Learned procedures

### Voyager paper

- An agent is set up to play Minecraft and uses code to control the player.
- It creates a skill library to refine the programs it writes. Skills help with code generation for aspects of the game; if a skill is wrong or missing, the agent updates or adds one.
- A skill is code for a particular aspect, such as fighting zombies. The code is fed into GPT-3.5 to generate a program description; an embedding model embeds that description as a key, with the code as its stored value.
- To pick a skill, the agent summarises what it wants to do, embeds that summary, and queries the skill library. The closest embedding retrieves the corresponding code.

### Agent workflow memory

- Obtain a set of actions.
- Evaluate whether the actions helped answer the query.
- Induce a workflow from observed action patterns; common or helpful actions can be saved as a workflow and run again.

## Tiered memory hierarchy

### Skill files

- Skills are stored as Markdown files on the filesystem. Short snippets from each skill are appended to the system prompt so the agent knows which skills are available; the full skill is invoked when the agent reads its file.

### MemGPT

- Gives the LLM tools to manage its own memory.
- The LLM context window contains system instructions, working context, and a FIFO message queue.
- MemGPT writes data to persistent memory after receiving a system alert about limited context space.
- It can update previously stored information, search out-of-context data to bring relevant information back into the context window, and put documents into archival storage to search later, including with pagination.
- Updating the context often invalidates the KV cache.

![MemGPT architecture with system instructions, working context, FIFO queue, archival storage, and recall storage]({{ '/assets/courses/cs329z-agent-memory/figure-02.png' | relative_url }})

### MemoryOS

- Defines short-term, medium-term, and long-term memory.
- Data is first pushed to short-term memory, then progressively sent to medium- and long-term memory if accessed frequently.
- At each stage, it also processes the data and uses a tree structure to store it.

![MemoryOS architecture showing short-term, medium-term, and long-term memory for retrieval and response generation]({{ '/assets/courses/cs329z-agent-memory/figure-03.png' | relative_url }})

## Reflective memory

### Generative agents

- Agents perceive their environment; these observations are stored in a structure called the memory stream.
- Based on these observations, the architecture retrieves relevant memories and uses them to determine an action.
- Retrieved memories can also form long-term plans and reflections.

![Generative-agent architecture connecting perception, a memory stream, retrieval, action, planning, and reflection]({{ '/assets/courses/cs329z-agent-memory/figure-04.png' | relative_url }})

## Memory maintenance

### Sleep-time compute

- In standard practice, no compute is applied between conversations with the user; this is called sleep time.
- The paper proposes using sleep time to think about prior conversations and plan ahead, reducing test-time compute when the conversation resumes.

![Sleep-time compute diagram contrasting raw context at test time with learned context prepared between queries]({{ '/assets/courses/cs329z-agent-memory/figure-05.png' | relative_url }})

### A-Mem

- Agentic memory for LLM agents.
- Traditional memory systems require predefined access patterns. A-Mem enables dynamic memory operations using a separate agent to manage the memory.

![A-Mem comparison between predefined memory access and agentic memory management]({{ '/assets/courses/cs329z-agent-memory/figure-06.png' | relative_url }})

### Mem0

- A workflow manages memory and works with a Zep knowledge graph.
- The workflow detects conflicts and can update memories.
- Its four actions are ADD, UPDATE, DELETE, and NOOP.

![Mem0 extraction and update workflow with ADD, UPDATE, DELETE, and NOOP actions]({{ '/assets/courses/cs329z-agent-memory/figure-07.png' | relative_url }})
