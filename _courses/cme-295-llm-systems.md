---
title: "CME 295 - LLM systems"
date: 2026-12-07
---

- Transformers typically take the decoder part of a transformer and scale it up

## Flash attention

- In traditional softmax attention the QK matrix formed becomes very large
- HBM compared to SRAM is 1 order of magnitude slower but can store these big matricies, S = QK and store S in HBM
- Because HBM is slower, we want to limit number of times it is used
- Softmax introduces nonlinearity, but is also dependant on the entire series to compute
- ![Softmax attention separated into numerator and denominator]({{ '/assets/courses/cme-295-llm-systems/figure-01.png' | relative_url }})
- Softmax can be split into a numerator and denominator, and each can be computed iteratively
- ![Iterative numerator and denominator for a softmax attention example]({{ '/assets/courses/cme-295-llm-systems/figure-02.png' | relative_url }})
- Multiplytin by an exponential can make the numbers very large, which can lead to instabilities
- To avoid can multiply both the numerator and denominator by the e^(biggest number in the set so far )
- ![First step of numerically stable softmax attention with running maximum m1]({{ '/assets/courses/cme-295-llm-systems/figure-03.png' | relative_url }})
- m_1 keeps track of largest number

  ![Second step of stable softmax attention updating the running maximum, numerator, and denominator]({{ '/assets/courses/cme-295-llm-systems/figure-04.png' | relative_url }})
- ![Blocks of Q, K, and V loaded into SRAM to compute blocks of attention output]({{ '/assets/courses/cme-295-llm-systems/figure-05.png' | relative_url }})
- Dont need to do all of QK^T at once (as previously it would require storing all of S to make softmax work), can send small chunks to output so fewer reads and writes to HBM
- During training they also found it to be better to recompute S via the SRAM rather than store it in HBM

## Distributed training

- Data parallelism: divide batches of data across devices
- ZeRO is a solution called Zero Redundancy Optimiser
- It can shard the optimiser states (like those in Adam), gradients and parameters which does cause a slow down as not all weights are on the device
- Model parallelism: split the model computation across several devices
- tensor parallelism: split independent matrix multiplications (eg seperate attention heads) across different devices
- Pipeline parallelism: split the model layers across different devices

![Pipeline parallelism across devices showing forward and backward passes]({{ '/assets/courses/cme-295-llm-systems/figure-06.png' | relative_url }})

- Problem is that GPUs may end up idle during training as they cannot proceed until they recieve updates from other GPUS in next layers, this is called bubble
- Context Parallelism: split the queries amongst devices, and comput the k and v for each device and then share their parameters when the other device needs it, eg device 1 takes query 1, device 2 takes query 2, and then share kv for what is needed
- Expert Parellelism: Put experts on different devices, the router will assign experts as usual and then the token will go to the device with right experts and then come back

## Inference optimisation

- Time till first token (TTFT): time waiting in queue + time for prefil
- Time per output token (TPOT): time autoregressively generating tokens
- Time To last token (TTLT): total time taken till last token generated
- Roofline model shows computational throughput (FLOPS) vs arithmetic intensity (compute/memory operations) hits a plateau, at a certain point of arithmetic intensity, computational througput does not increase, after that point opertaions become compute bound
- KV cache: keep keys and values in cachse (deepseek MLA (multihead latent attention) will have a compression matrix with one latent vector representing both k and v values)
- Paged attention: group KV cache for tokens in a page to allow for better filling of GPU memory
- Speculative decoding: use a weaker LLM to generate tokens and use a strong LLm to check them
