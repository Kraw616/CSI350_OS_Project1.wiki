## First-In-First-Out (FIFO)

FIFO scheduling is a simple, non-preemptive scheduling strategy. Processes are served on a first come, first served basic; the process that arrives first is given priority, and runs uninterrupted until it is finished. Ties are broken by choosing at random, or chronological order (obviously). 

## Shortest Remaining Time (SRT)

SJF scheduling is a preemptive scheduling strategy that is similar to SJF (shortest job first), which is similar to FIFO except it prioritizes the processes with the lowest service/burst times (the processes that will take the shortest amount of time to finish). The main difference between SRT And SJR is that SRT is pre-emptive, meaning that whenever a process with a shorter burst time arrives into the system, it gets swapped onto a processor. This strategy also breaks ties through random choice, or chronological order (if they have the same service time).

