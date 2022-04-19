## Overall Description
Overall, there are a couple of anomalies in my results that likely stem from some error. However, there are also results that make sense given my understanding of these scheduling methodologies.

The main consistency is that, as predicted, SRT gave significantly lower wait time than FIFO in Scenarios 1-3. This makes sense because SJR (which is non-preemptive SRT) always gives the shortest wait time for processes if they all arrive at the same time. Sadly, we cannot compare Scenario 4, but I would imagine the wait time would be less that FIFO scenario 4.

One oddity that may point to an error in my program is that the average service time differs from scenarios 1&2 and scenarios 3&4. I would predict that this number stays the same, because it is the average service time of the processes which is determined before the simulation even happens. 

Another artifact in the data comes from the FIFO scenario 4 output. It was my prediction that it would have a longer total turnaround time compared to at least scenario 1, but my output suggests that it was quicker. This does not make sense to me since this is the scenario where processes arrived at different times, which in my mind would would make the whole thing take longer. This may be due to an error in the program/logic. 


## Results
- TT = turnaround time
- WT = wait time
- \# CS = Number of context switches
- ST = service time
- AT = arrival time
- MR = memory requirement

### FIFO

| Scenario | Seed | Total TT | Avg. TT | Avg. WT | # CS | Avg. ST | Avg. AT | Avg. MR |
| :------: | :--: | :------: | :-----: | :-----: | :--: | :-----: | :-----: | :-----: |
|    1     |  5   |10056068931|201121378|4411199619| 54 |775752039|    0    |    4    |         
|    2     |  5   |15334414818|306688296|5660803734| 51 |775752039|    0    |    4    |         
|    3     |  5   |17248511330|344970226|5425610650| 54 |884090678|    0    |    4    |         
|    4     |  5   |9596548466 |191930969|3958315426| 54 |745959578|678110318|    4    |         

| Scenario | Seed | Total TT | Avg. TT | Avg. WT | # CS | Avg. ST | Avg. AT | Avg. MR |
| :------: | :--: | :------: | :-----: | :-----: | :--: | :-----: | :-----: | :-----: |
|    1     |  30  |9223196100|184463922|3910400255| 54 |683021308|    0    |    4    |         
|    2     |  30  |16392544542|327850890|5112644968| 51 |683021308|    0    |    4    |         
|    3     |  30  |24865071895|497301437|4949202863| 54 |973341981|    0    |    4    |         
|    4     |  30  |8239730643 |164794612|3057326922| 54 |607427815|600469996|    4    |

Table 1. Tabular form of results for the scheduling simulation using the FIFO algorithm. Here, results are shown for 2 separate seeds (5 & 30), and stats are shown for each scenario (1-4). 

As you can see, average memory requirement did not change because a range between 1-8 is randomly assigned. Arrival time is not considered until scenario 4, hence the 0's. Interpretation follows in the "Graphs/Visuals & Discussion" section below.

### SRT

| Scenario | Seed | Total TT | Avg. TT | Avg. WT | # CS | Avg. ST | Avg. AT | Avg. MR |
| :------: | :--: | :------: | :-----: | :-----: | :--: | :-----: | :-----: | :-----: |
|    1     |  5   |10165958036|203319160|3192797521| 54 |775752039|    0    |    4    |
|    2     |  5   |14976217513|299524350|4027971350| 52 |775752039|    0    |    4    |         
|    3     |  5   |18299787290|365995745|3856032448| 54 |866212013|    0    |    4    |         

| Scenario | Seed | Total TT | Avg. TT | Avg. WT | # CS | Avg. ST | Avg. AT | Avg. MR |
| :------: | :--: | :------: | :-----: | :-----: | :--: | :-----: | :-----: | :-----: |
|    1     |  30  |9058718465|181174369|2548893852| 54 |683021308|    0    |    4    |         
|    2     |  30  |16413729461|328274589|3427693746| 51 |683021308|    0    |    4    |         
|    3     |  30  |23721967334|474439346|3099702800| 54 |902509991|    0    |    4    |         

Table 2. Tabular form of results for the scheduling simulation using the SRT algorithm. Here, results are shown for 2 separate seeds (5 & 30), and stats are shown for each scenario (1-3). 

As you can see, average memory requirement did not change because a range between 1-8 is randomly assigned. Arrival time is not considered until scenario 4 (not shown), hence the 0's. Interpretation follows in the "Graphs/Visuals & Discussion" section below.

## Graphs/Visuals & Discussion

***NOTE: These data are from <ins>seed 5</ins>.**

### FIFO Comparison
1.
<img width="363" alt="image" src="https://user-images.githubusercontent.com/90266389/164115333-a78115b2-211c-4cc5-9b5c-4f5133574a20.png">

Fig 1. Graphical comparison of the FIFO algorithm and all the scenarios. Graphed are total turnaround times, average turnaround times, and average wait times. 

As you can see, the scenario had a large effect on these output statistics. From scenario 1-3, total turnaround time increases, indicating that the simulation took longer. This makes sense, as in scenario 2 there were some processors that could not fit processes, so they had to be idle until another processor with more space filled up. In scenario 3, it took longer for the system because some of the processor had slower speeds. However, as mentioned before, data for scenario 4 suggests that it performed faster than the other scenarios, which is unlikely. In my mind, it makes sense that scenario 1 and 3 had shorter wait times that 2 because in 2 sometimes a process would have to wait in the system until a processor with enough space opened up, which may have taken many cycles.

### FIFO vs. SRT **(left bars/purple bars = FIFO, right/green bars = SRT)**
2.
<img width="364" alt="image" src="https://user-images.githubusercontent.com/90266389/164115355-ef1d6670-a44a-4206-8c8e-7a47e3176024.png">

Fig 2. Graphs the three main statistics of FIFO and SRT scheduling in scenarios 1-3 (because SRT scenario 4 is unavailable). The data in this graph is "zoomed in" in the following graphs.

As I might expect, these two algorithms did not vary much in average turnaround time or total turnaround time because the same processes are getting done; the real difference is in wait time, which is even more apparent in the following graphs.

3.
<img width="366" alt="image" src="https://user-images.githubusercontent.com/90266389/164115364-e4eeda61-36c0-48c1-84cc-8fb33c6900f2.png">

Fig 3. FIFO and SRT average turnaround times for scenarios 1-3.

I think that it is hard to draw any conclusions from this graph without doing a couple more seeds, since there seems to be no trend based on this one seed. I do initially find it odd that scenario 3 for SRT had a higher average turnaround time, because I would expect processes to get done "quicker" in SRT. However, the general increase as you go up the scenarios is apparent.

4.
<img width="363" alt="image" src="https://user-images.githubusercontent.com/90266389/164115371-2d185f25-2d6a-4972-aa45-1fe6c3b32314.png">

Fig 4. FIFO vs. SRT wait time for scenarios 1-3.

 As expected, SRT has a much lower average wait time that FIFO. As mentioned before, this makes sense because since every process arrives at the same time, the most optimal scheduling for low wait time would be SRT; a process does not spend extraneous time in the system, only however much to finish what came before it. In short, SJF/SRT gives the lowest possible average waiting time for a specific set of processes.

5. 
<img width="365" alt="image" src="https://user-images.githubusercontent.com/90266389/164115380-19838cfd-d67a-453e-9b57-41884d94b924.png">

Fig 5. FIFO vs. SRT total turnaround time (time it took the system to run simulation). 

Once again, I might like to have multiple seeds and data to take conclusions from this. I would initially think that SRT would have a lower total turnaround time, but it also makes sense that that might not be the case. In FIFO, a large process may start earlier, instead of having to wait all the way until the end of the queue to make progress. In SRT, large processes may get "starved" of time on the processor until the end of the queue. 

