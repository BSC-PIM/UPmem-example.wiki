---
**ℹ️**
You can check the journal of the same page [here](https://pear-alphabet-f00.notion.site/What-is-UPmem-e31395785624447686f0d14a438a2c0d?pvs=4)

---

# What is UPmem?

First, I should mention that all of these notes are mostly based on my understanding and may have some errors.

Take a look at [Why and How?](https://www.notion.so/Why-and-How-1400ff5adf8543048ef32f3c534482a3?pvs=21) If you don’t know about PIM.

# Introduction

UPmem is a general purpose chip. It is a near-memory processing chip. These chips can be placed on DIMMs. 

![UPmem DIMM](https://github.com/BSC-PIM/UPmem-example/blob/main/source/UPmem-intro/DIMM.png)


The goal of UPmem is to reduce the data movement by computing where the data is.

# DIMM and Chip

The above picture shows a DIMM which contains several UPmem chips. Each of these chips contains a 4GB DRAM plus some external SRAM that works similar to a texture memory.

Each Chip contains 8 DPUs which are the main unit of these chips.

# DPU

Here is the closer look.

![Untitled](https://github.com/BSC-PIM/UPmem-example/blob/main/source/UPmem-intro/DPU.png)

As you can see, each DPU has access to a 64-MB DRAM bank and also contains 64-KB SRAM that works as a scratchpad. The inner pipeline is in-order and contains 14 stages. Each DPU is able to run 24 threads (tasklets). The Dispatch stage is responsible for choosing a thread to push its instruction into the pipeline. An important thing to note is that each thread can occupy only one stage of the pipeline. Therefore, if the program is run by a single thread (tasklet), the program can't benefit from the pipeline.

WRAM is responsible for assigning stack and heap to each thread. The code section is also saved in WRAM. 


<br>

---
**👀**
I am a bit busy at the moment, but I will provide more information about the architecture when I have some free time. 😇

---