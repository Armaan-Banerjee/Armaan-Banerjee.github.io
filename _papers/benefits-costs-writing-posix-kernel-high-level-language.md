---
title: "The benefits and costs of writing a POSIX kernel in a high-level language"
date: 2026-12-07
authors: "Cody Cutler, M. Frans Kaashoek, Robert T. Morris"
paper_url: "https://pdos.csail.mit.edu/6.1810/2023/readings/biscuit.pdf"
---

## Abstract

- Paper evaluates use of high level language with garbage collection to create a POSIX style kernel
- They wrote Biscuit, a kernel written in Go that implements virtual memory, mmap, sockets, file system etc
- Biscuit made use of Go's high level features like maps and channels

## Introduction

- C has been the defualt language for operating systems, however requires specialised epxereince and low level bugs are common
- High level languages provide type and memory safety and abstractions to reduce bugs
- Biscuit has 28 thousand lines of go, 1546 of assembly and no C
- They used static analysis to determine how much heap memory each system call and kernel activity needs and syscalls wait till it can recieve that much heap, and are guaranteed to succeed avoid need for failure recovery
- They found Go's garbage collection costs 3% of the CPU and for NGINX, the longest garbage collection related puase was 115 microseconds, and maximum weight time (when multiple pauses occured) was 600 microseconds
- They modified Biscuit to compare it with a C kernel and found C was between 5 and 15% faster, they also found that linux was around 10% faster than biscuit

## Motivation

- C is popular becuase of pointer arithmetic, no type enforcement, explicit memory allocations, and doesnt have a complex runtime, is is very fast
- In a hgih level language, automatic memory management reduces bugs, type safety can detect bugs, and runtime methods help with abstraction
- Buffer overflow, use after free and bugs caused by C's lack of type enforcement are greatlly reduced
- High level languages are much better for concurrency too, worker threads are harder toimplement in C
- However, garabce collection causes delays

## Overview

- Runs on 64 bit x86
- The boot block loads Biscuit and the go runtime and a "shim" layer
- As the Go runtime which is used most unmodified, expects kernel features for memory allocation and execution contexts like threads, the shim layer provides these functions, and runs during the initialisation, eg to pre-allocate memory for the go kernel heap
- Biscuit provides the standard POSIX interface like fork, exec, a user process has a virtual address space and can use multiple threads
- A kernel goroutine is created for each user thread which executes system calls and handles page faults
- Biscuit schedules the kernel goroutines, executing the user thread in user mode and uses timer interrupts to switch pre-emptively
- A biscuit device interrupt handler makrs an associated device driver goroutine as runnable and returns
- The Go runtime does not mask interrupts during sensitive interupts which limits functionality of interrupt handlers
- Biscuit runs in parallel, and uses go mutexes and channels
- Biscuit uses traditional virtual memory, cope on write, and lazy maps (PTE only populated when process page faults and when mmap called)
- Biscuit implements a file system with core POSIX file system calls, with caches for blocks, vnode and file name lookup
- The file system also incudes a journal which commits updates and batches transactions
- Biscuit implements a TCP/IP stack and driver
- Biscuit does not support scheduling priority, as it relies oon the Go runtime scheduler, and is only optimised for cpus with a small number of cores, and does not implement swapping and does not ave ASLR or other security features

## Garbage collection

- Go uses a concurrent parallel mark and sweep collector
- When the collector is idle, the runtime allocates from free lists by last collection, and when this free space drops below a threshold, concurrent collection occurs
- During this collection, it follows pointers and find reachable objects, and also allows execution to occur
- Writes to objects that are alread tracked by the collector are protected with "write barriers" so new pointers will be traced
- The collector suspends exeuction on all cores at the beginning to enable write barrier on all cores, and at the end to make sure all objects have been marked, and usually last a few dozen microseconds
- The collector rebuild free lists from the unmarked memory, whilst Biscuit is executing and then goes back to idle state
- At boot time, Biscuit allocated a fixed amount of RAM as 1/32nd of total RAM, Go normally expands heap memory when live data goes over half the heap, Biscuit turns this off
- Biscuit is designed to tolerate heap exhaustion, and can identify bad citizen processes that try and allocate excessive memory
- It purges caches and soft state as heap nears exhaustion
- Code at the start of system calls wait till there is enough heap space to complete it
- A kernel thread watches for processes that are consuming lots of kernel heap when the heap is near exhaustion and kills them
- This is beneficial as kernel code does not deal with heap allocation failure which cuases many bugs in other projects, and avoids deadlocks as syscalls wait without holding the locks
- The killer thread can kill a valuable process however, there is no standard defined in POSIX for the kernel to gracefully remove some resources for a process
- In between collections, the amount of live heap data is not known, therefore Biscuit uses 3 counters to over-estimate the amount of live heap data, g is amount of live data marked by previous collection, c is total amount of reservations made by system calls that have comleted, and n is reservations made by system calls still executing
- C is seperated from n for system calls lasting longer than a collection, after a collection c = 0 but n can be positive
- They also developed a tool called MaxLIVE which determines the amount of live memory, s for each system call which tries to detect statically when memory can no longer be live
- MaxLive examines the call graph to detect possible allocations, then uses escape and pointer analysis to detect when an allocation could be dead from a point on the call graph
- It handles go, defer, maps and slices as well, go whcih creates a goroutine must reserve memory, defer does not use any more memory but MaxLive considers it an allocation, for maps and slices they generaly double when too much is used, MaxLive cannot predict when this will happen, so the Biscuit source had to be annoted with maximum sizes of the slices and maps
- For loops where MaxLive cannot determine the bounds for number of iterations, annotations were provided, for around 20 there was no useufl way to annotate them such as iterating over a director's data blocks during path lookup, for these deep reservations are used where each iteration of the loop tries to reserve enough heep for just one iteration, if there is not enough free heep, the loop aborts and waits
- Long running kernel threads has its own kernel heap reservation, but have to be able to have enough to exit when the killer thread kills a process, and so they cannot release their heap reservation as otherwise they may lose out of enough memory to nto be able to exit
- The killer thread is woekn up when the system call's reservation fails, and first waits for a garbace collection, if there isnt enough memory after this, it asks each cache to purge entries and then collects again, if this doesnt work it then kills the process with largest number of mapped memory regions, file descriptors and threads and kills it, after this it goes back to sleep
- However, Biscuit relies on the garbage collection working correctly, but sometimes it needs to allocate memory during a collection, eg when the work stack of outstanding pointers to scan, however they determine this to be a rare scenario
- They disabled dedicated garbage collector worker threads so application threads aren't competing with garbage collection threads for CPu, they reduced the size that large objects are broken into from 128kb to 10kb

## Evaluation

- They found Go better to work with and garbage collection did not significantly slow it down
