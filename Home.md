# Welcome to the CSI350 Operating Systems Project #1 wiki!
Author: Jacob Krawitz

## Summary:
This is a simulation of a computer's process scheduler in C++, using different algorithms and strategies discussed in class. Processes are assigned to one of four different processors, which have different characteristics depending on the scenario (see below). There will be 50 processes, all with randomly generated service times and memory requirements. The algorithms simulated are FIFO (first in first out) and SRT (shortest remaining time). 


Scenarios:

1. All four processors are identical with a speed of 3GHz and a memory capacity of 8GB.
2. All four processors have identical speeds, 3GHz, but varying memory availability. P1 and P2 have 2GB, P3 has 
4GB, and P4 has 8GB.
3. All four processors have identical memory availability, 8GB, but varying speeds. P1 and P2 are 2GHz, P3 is 3GHz, 
and P4 is 4GHz.
4. All four processors are identical with a speed of 3GHz and a memory capacity of 8GB. Your system must handle 
the processes based on their arrival times, i.e. you cannot inspect the entire set of processes, but must schedule 
them as they arrive in the system.

Algorithms:

1. First In First Out (FIFO)
2. Shortest Remaining Time (SRT)

***Note: SRT Scenario 4 is not finished, but logically explained in program and in Overall Simulator Explanation**

## Links:
- [Scheduling Methodologies](https://github.com/Kraw616/CSI350_OS_Project1/wiki/Scheduling-Methodologies)
- [Overall Simulator Explanation](https://github.com/Kraw616/CSI350_OS_Project1/wiki/Overall-Simulator-Explanation)
- [Results](https://github.com/Kraw616/CSI350_OS_Project1/wiki/Results)
