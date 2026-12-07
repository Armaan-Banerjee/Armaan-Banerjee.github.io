---
title: "ZeRO: Memory Optimizations Toward Training Trillion Parameter Models"
date: 2026-12-07
authors: "Samyam Rajbhandari, Jeff Rasley, Olatunji Ruwase, Yuxiong He"
paper_url: "https://arxiv.org/pdf/1910.02054"
---

## Abstract

- Zero Redundancy Optimizer (ZeRO) was developed to optimize memory and improve training speed while scaling models to one trillion parameters and beyond.

## Introduction

- Data parallelism (see CME295) does not reduce memory per device. Other parallelism techniques (CME295) make trade-offs between functionality, memory, and compute.
- Model parallelism was the best technique at the time, but struggled to scale beyond 10B parameters: it partitions layers across devices and therefore requires communication between layers.
- For large models, most memory is occupied by model states: parameters, gradients, and optimizer states (momentum and variance in Adam).
- Data parallelism (DP) has good compute efficiency but poor memory efficiency, while model parallelism (MP) has poor compute efficiency but good memory efficiency. Both retain all model states even though not all may be needed at all times.
- ZeRO-DP enables data parallelism with ZeRO, combining DP's compute efficiency with MP's memory efficiency. It partitions model states instead of replicating them and uses a dynamic communication schedule during training.
- There are three optimization stages: optimizer-state partitioning (P_os), giving a 4× memory reduction with the same communication volume as DP; gradient partitioning (P_os+g), giving an 8× overall memory reduction with the same communication volume as DP; and parameter partitioning (P_os+g+p), whose reduction scales with the number of GPUs (e.g., 16 GPUs give 16× overall memory reduction), with 50% more communication at this stage.

![Figure 1 from the paper: per-device memory consumption of model states under baseline DP and the three stages of ZeRO-DP]({{ '/assets/papers/zero-memory-optimizations/figure-1.png' | relative_url }})

- Overall, the notes estimate that a trillion-parameter model could fit on 1,024 GPUs: they give "15Tb" for the model and 16 GB per device.
- ZeRO-R optimizes residual-state memory: activations, temporary buffers, and memory fragments.
- ZeRO-R has three measures: partition activations (which must be saved for backpropagation) to avoid the activation replication of existing MP approaches, with the option to use CPU memory; limit temporary-buffer size; and manage memory fragmentation to avoid allocation failures even when enough total free memory remains. The fragmentation strategy observes tensors during training and actively manages memory.
- ZeRO-DP and ZeRO-R together form ZeRO. This makes MP less attractive, though MP can be used with ZeRO-R to reduce activation memory or when the batch size is too large for good convergence.
- With MP, ZeRO's maximum memory reduction is N_d × N_m, the DP degree multiplied by the MP degree.

## Memory requirements for models

- The paper considers a 1.5B-parameter GPT-2 model (the paper is from 2020): despite requiring 3 GB for weights, it cannot be trained on one GPU because of model-state and residual-state memory.
- The source notes flag a typo in the ZeRO paper but do not identify it.
- Mixed-precision training was the prevailing approach: parameters and activations are stored in FP16, and the forward and backward passes also use FP16; the optimizer keeps an FP32 copy of parameters and optimizer states for updates after backpropagation.
- With Adam, parameters and gradients take 2 bytes each per parameter; the FP32 copy of parameters, momentum, and variance takes 4 bytes each, totaling 16 bytes per parameter of model-state memory.
- Activations also occupy substantial memory. Activation checkpointing/recomputation can reduce this memory by a square-root factor, but increases computation by a third.
- Temporary buffers store intermediate results, for example in gradient all-reduce and gradient-norm computations. They often use FP32 and could take 6 GB in a 1.5B-parameter model.
- Fragmentation can exhaust usable memory while free memory remains, costing as much as 30% of capacity in the worst case.

## ZeRO insights

- ZeRO's main goal is to reduce the memory footprint while remaining efficient.
- For optimizer-state partitioning, optimizer states are divided into N_d equal partitions, where N_d is the DP degree. The nth data-parallel process (usually a GPU) only updates the nth partition, so it stores 1/N_d of optimizer states and updates 1/N_d of parameters.
- In the earlier example, 12 additional bytes per parameter are partitioned. Dividing these by the number of data-parallel processes makes their per-device cost nearly negligible at sufficient scale, reducing model-state memory from 16 to about 4 bytes per parameter (4× reduction).
- Each data-parallel process only needs gradients for its assigned parameter partition. During backpropagation, gradients are reduced for the process responsible for updating those parameters, reducing gradient memory from 2 bytes per parameter to 2/N_d bytes per parameter. This is reduce-scatter; for efficiency, gradients belonging to a particular partition are bucketed and reduced together.
- When parameters outside a process's partition are needed for the forward and backward passes, they are broadcast by the owning data-parallel process. This raises communication cost to 1.5× standard DP.
- With partitioned activation checkpointing, activations computed in the forward pass are partitioned among model-parallel processes (usually GPUs) until they are needed for backpropagation. ZeRO uses all-gather to reconstruct replicated activations; only partitioned checkpoints, rather than replicated copies, are stored, and these checkpoints can be offloaded to the CPU.
- For speed, libraries fuse parameters into a single buffer before applying operations; a buffer that grows with model size consumes too much memory. ZeRO instead chooses an efficient bounded buffer size.
- Fragmentation can cause out-of-memory errors before all memory is used, and searching for contiguous memory also hurts efficiency. ZeRO defragments memory by pre-allocating contiguous chunks for activation checkpoints and gradients.
