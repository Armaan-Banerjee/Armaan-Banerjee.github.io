---
title: "CS329Z: Function calling and MCP"
date: 2026-12-07
---

![Accuracy by position of the answer in retrieved documents, showing the lost-in-the-middle effect]({{ '/assets/courses/cs329z-function-calling-and-mcp/figure-01.png' | relative_url }})

- LLMs struggle to find answers towards the middle of a document; this is called "lost in the middle."
- RAG performance saturates quickly: after 10–20 documents, performance stops rising.
- Retriever performance can be as high as 90% for a large number of documents.

![Reasons LLMs need tools: computation, post-cutoff and private data, and access to external systems]({{ '/assets/courses/cs329z-function-calling-and-mcp/figure-02.png' | relative_url }})

- LLMs need tools to interact with the environment, including post-cutoff and private data; tool calls can also aid the LLM, for example with a calculator.

## Calling tools: Toolformer

- LLMs can be taught to use tools. Toolformer trains them to decide which API to call and how to call it.
- Toolformer introduces only five callable tools.
- The notes describe supervised learning with demonstrations for each API (the accompanying slide calls it self-supervised).

![Toolformer examples incorporating question answering, a calculator, translation, and search calls into text]({{ '/assets/courses/cs329z-function-calling-and-mcp/figure-03.png' | relative_url }})

- Generate a dataset augmented with API calls, then fine-tune the AI on the dataset.
- First, for a given input, select positions and sample API-call candidates.

![Toolformer samples API calls at selected positions in an input sequence]({{ '/assets/courses/cs329z-function-calling-and-mcp/figure-04.png' | relative_url }})

- Execute the proposed API calls, then filter out those that do not reduce the loss for the following tokens through the end of the sequence, as measured by weighted cross-entropy loss.

![Toolformer weighted cross-entropy loss and filtering criterion comparing executed and unexecuted API calls]({{ '/assets/courses/cs329z-function-calling-and-mcp/figure-05.png' | relative_url }})

- The circled weighting term introduces decay, so tokens immediately after the call matter more.
- Compare the loss with making no API call and with making an API call but not executing it; keep the call if it reduces the loss by at least a threshold.

![Toolformer filtering example: no call has loss 2.5, unexecuted call 2.1, and executed call 0.8]({{ '/assets/courses/cs329z-function-calling-and-mcp/figure-06.png' | relative_url }})

- In the example, the executed API call has a loss of 0.8 versus 2.1 for the unexecuted call, reducing loss by 1.3.
- In ToolkenGPT, each tool is represented as a token (a "toolken") with a learned embedding. When a toolken is generated, the LLM completes the arguments for the tool to execute.

![Toolken embedding training example and loss that skips tool-result tokens]({{ '/assets/courses/cs329z-function-calling-and-mcp/figure-07.png' | relative_url }})

- In ToolkenGPT, result tokens are not used to calculate the loss.

## Scaling to many tools: Gorilla

- A fine-tuned LLaMA model, ToolLLaMA, can use a neural API retriever to recommend appropriate APIs from a collection of over 16,000.
- ChatGPT was used to generate instructions and context for APIs, including what arguments they take.
- To build ToolBench, ChatGPT was asked questions and its use of tools to answer them was recorded as solution paths, including which tools worked and which did not.

![ToolLLaMA pipeline: API collection, generated instructions and solution paths, ToolBench, retriever, and fine-tuning]({{ '/assets/courses/cs329z-function-calling-and-mcp/figure-08.png' | relative_url }})

- Gorilla aims to connect LLMs with many APIs.

![Gorilla pipeline for curating API calls, generating instruction pairs, retrieving APIs, and executing calls]({{ '/assets/courses/cs329z-function-calling-and-mcp/figure-09.png' | relative_url }})

- Gorilla also uses GPT-4 to generate synthetic instruction data.
- Retrieval-aware training fine-tunes the model using retrieval context, including both correct and incorrect retrievals, to make it more robust to low-quality retrieval rather than always trusting the retriever.
- Abstract syntax tree (AST) subtree matching measures hallucination by checking whether the generated call's syntax can be formed from the available APIs.

![AST subtree matching of a generated torch.hub.load call against available API paths]({{ '/assets/courses/cs329z-function-calling-and-mcp/figure-10.png' | relative_url }})

- In the example, the allowed next tokens are determined by the `torch.hub` API tree; if `hub` were not an allowed branch, the model would be hallucinating.

## Standard interfaces

- Previous examples change the model through training to fit the tools. Instead, tools should be describable so any model can use them without fine-tuning.

![Three interface generations: REST API, function calling, and MCP]({{ '/assets/courses/cs329z-function-calling-and-mcp/figure-11.png' | relative_url }})

- REST is well known and simple, with GET, POST, PUT, and DELETE methods, but the model must know the URL, parameter names, and response shape.
- Function calling uses JSON Schema to define a tool, but tools written for one API have to be rewritten for another API.
- An MCP host is an AI application (such as Claude Desktop) that can spawn MCP clients, each with a dedicated connection to an MCP server.

![MCP host containing clients with dedicated connections to local and remote MCP servers]({{ '/assets/courses/cs329z-function-calling-and-mcp/figure-12.png' | relative_url }})

- MCP supports tool discovery: a client asks a server which tools it has, and the server responds with a JSON list containing each tool's name, description, and input schema.

![MCP tools/list request and response with tool name, description, and JSON input schema]({{ '/assets/courses/cs329z-function-calling-and-mcp/figure-13.png' | relative_url }})

- The client can then request tool execution, asking the server to run a named tool with arguments.

![MCP tools/call request with a tool name and arguments, and a response containing the result]({{ '/assets/courses/cs329z-function-calling-and-mcp/figure-14.png' | relative_url }})

## Reliability

- See the [Gorilla leaderboard](https://gorilla.cs.berkeley.edu/leaderboard.html).

![Definitions of pass^k for all k sampled trials succeeding and pass@k for at least one succeeding]({{ '/assets/courses/cs329z-function-calling-and-mcp/figure-15.png' | relative_url }})

- In the original pass@k metric, different APIs may be used in different samples; pass^k instead requires all k trials to succeed, measuring stability.
