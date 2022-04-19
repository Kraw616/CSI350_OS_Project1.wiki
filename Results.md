## Overall Description
Overall, there are a couple of anomalies in my results that likely stem from some error. However, there are also results that make sense given my understanding of these scheduling methodologies.

The main consistency is that, as predicted, SRT gave significantly lower wait time than FIFO in Scenarios 1-3. This makes sense because SJR (which is non-preemptive SRT) always gives the shortest wait time for processes if they all arrive at the same time. Sadly, we cannot compare Scenario 4, but I would imagine the wait time would be less that FIFO scenario 4.

One oddity that may point to an error in my program is that the average service time differs from scenarios 1&2 and scenarios 3&4. I would predict that this number stays the same, because it is the average service time of the processes which is determined before the simulation even happens. 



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


## Graphs/Visuals

### FIFO Comparison
<img width="363" alt="image" src="https://user-images.githubusercontent.com/90266389/164115333-a78115b2-211c-4cc5-9b5c-4f5133574a20.png">

Fig 1.

### FIFO vs. SRT
<img width="364" alt="image" src="https://user-images.githubusercontent.com/90266389/164115355-ef1d6670-a44a-4206-8c8e-7a47e3176024.png">

Fig 2. 

<img width="366" alt="image" src="https://user-images.githubusercontent.com/90266389/164115364-e4eeda61-36c0-48c1-84cc-8fb33c6900f2.png">

Fig 3.

<img width="363" alt="image" src="https://user-images.githubusercontent.com/90266389/164115371-2d185f25-2d6a-4972-aa45-1fe6c3b32314.png">

Fig 4.

<img width="365" alt="image" src="https://user-images.githubusercontent.com/90266389/164115380-19838cfd-d67a-453e-9b57-41884d94b924.png">

Fig 5.

