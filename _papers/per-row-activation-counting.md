---
title: "Per-Row Activation Counting on Real Hardware: Demystifying Performance Overheads"
date: 2026-12-07
authors: "Jumin Kim, Seungmin Baek, Minbok Wi, Hwayong Nam, Michael Jaemin Kim, Sukhan Lee, Kyomin Sohn, Jung Ho Ahn"
paper_url: "https://arxiv.org/pdf/2507.05556v1"
---

## Abstract

- Per-row activation counting (PRAC) is a way to prevent DRAM disturbance, and changes DRAM timing parameters, which often causes performance overheads in simulators
- A real performance analysis of PRAC shows that the average overhead is 1.06% and the maximum is 3.28%

## Introduction

- Under PRAC, each DRAM row carries an activation counter alongside its data; at every precharge, DRAM performs a read-modify-write operation which changes DRAM timing parameters
- Simulators showed that PRAC could have an overhead of 9.7% on average
- Simulators, however, are frequently different from real-world hardware

## PRAC and DRAM timing

- DRAM access involves a memory controller issuing commands to a bank, a 2D array of rows and columns

![Figure 1 from the paper: DRAM command timing without and with PRAC, alongside a table comparing DDR5-4800 timing parameters]({{ '/assets/papers/per-row-activation-counting/figure-1.png' | relative_url }})

- The memory controller issues sequences of commands while following timing constraints: an activate (ACT) opens the row, and after the timing constraint tRCD a read (RD) or write (WR) command can be issued; data can be accessed after tCL
- For multiple reads or writes to the same row, the tCCD_L timing must be met
- To access a different row in the same bank, a precharge (PRE) must be issued after tRAS, the minimum gap between ACT and PRE
- Each DRAM bank has a row buffer that stores the currently activated row; another access to the same row is a row-buffer hit and can proceed without a new ACT
- A row-buffer miss occurs when a different row in the same bank is accessed, requiring PRE then ACT
- The memory controller's row-buffer management policy can be open, keeping rows open to anticipate row-buffer hits, or close-page, aggressively precharging after each access to allow faster subsequent activations; modern systems normally use an adaptive policy
- PRAC gives every row the ability to count the number of ACTs issued on that row
- In PRAC DRAM, a PRE also updates the activation counter for the row, which changes timing parameters
- Specifically, tRP more than doubles so each row access takes longer, and tRC also increases so fewer consecutive ACTs can be issued; this causes more row-buffer misses, compounding the performance overhead

## Experiment

- The authors found that using a close-page policy minimises RBMPKI (row-buffer misses per kilo-instruction) and suggests PRAC is more practical than thought; the open-page policy performed worst
