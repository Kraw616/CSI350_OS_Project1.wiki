## Pieces of Functionality

The main pieces of functionality is as follows:

- Presenting the user with a menu and prompting them for choices
- Randomly seeding and generating 50 process objects depending on scenario choice
- Generating 4 processor objects depending on scenario
- Simulating FIFO scheduling
  - With standard processor capabilities (Scenario 1)
  - With varying processor memory capabilities (Scenario 2)
  - With varying processor speeds (Scenario 3)
  - With varying process arrival times (Scenario 4)
- Simulating SRT scheduling
  - With standard processor capabilities (Scenario 1)
  - With varying processor memory capabilities (Scenario 2)
  - With varying processor speeds (Scenario 3)
  - With varying process arrival times (Scenario 4) ***Note: Unfinished, best try/logic in program scheduling_srt.cpp**
- Calculating and outputting information such as:
  - Each process's service time, wait time, total time in system, etc.
  - Overall total turnaround time for the system, average wait time, and number of incurred context switches

Turnaround time calculation for each process:
- When the process finished (time of the system when process finishes) - that process's arrival time

Wait time calculation for each process:
- Total turnaround time of the system (how long system has been running) - that process's service time

Context switches are incurred every time a process is swapped onto a processor (including the initial 4 switches).

## Code Organization

The program is organized into 2 header .h files and 5 .cpp files:

- processes.h

Defines the class Process and Processor, used to store data needed to simulate a process's representation and a processor's capabilities. 

- functions.h

Contains method header comments and declarations for every method used in the .cpp files. Included by every subsequent file so that the program may be split up into multiple files.

- setup.cpp

Performs all functions necessary prior to the actual scheduling simulation; prompts user for choosing a scenario and algorithm, seeds and creates 50 processes and 4 processors accordingly, as well as defines other extraneous functions such as comparing arrival and service time methods. 

- fifo_and_srt.cpp

Defines methods that return the appropriate process to schedule next for FIFO and SRT, depending on the scenario. For example, a fifo() call in scenario 1 would return the front element of the process queue. Contains overloaded methods for scenario 4, because in that case the only parameter would be the queue of the arrived processes, rather than the whole process queue.

- scheduling_fifo.cpp

Contains the definition for the actual schedule_fifo() method. Taking into account the scenario chosen, loads initial processes onto the processors and performs a simulated FIFO schedule (details below). At the end, outputs each process in the order they were finished along with their service time, arrival time, memory requirement, wait time, and total time in the system. 

- scheduling_srt.cpp

Contains the definition for the actual schedule_SRT() method. Taking into account the scenario chosen, loads initial processes onto the processors and performs a simulated SRT schedule (details below). At the end, outputs each process in the order they were finished along with their service time, arrival time, memory requirement, wait time, and total time in the system. Similar to FIFO, although the process queue is sorted by service time at the beginning to simulate the shortest job being first (and reduce iterations through the process queue). 

- main.cpp

Contains the main method, the driver code. Stores the user's choice of scenario and algorithm through running their respective methods, and feeds these values into the other setup methods. If the chosen algorithm is 1 (FIFO), runs the schedule_fifo() method; otherwise runs the schedule_SRT() method. 

Another note on code organization is that the main loop for the scheduler (for most of the scenarios) is while(!process_queue.empty()), meaning that the simulation loops while there are processes in the queue. However, at process 46, there are 4 processes that still need to have work done on the processors, while there are 0 left in the process queue. To remedy this, after each while loop for each scenario, there is another check to see if any processors still have a process, and if so, to keep running the simulation. 

## Data Storage Components

As previously mentioned, I decided to represent a process in the system using objects defined by a Process class. Class attributes include: id, service time, arrival time, memory requirement, wait time, turnaround time, and cycles worked (cycles remaining). 

To represent a processor, I also chose a Processor class. The attributes in this class are: id, speed, memory capability, current process (what process is currently on the processor getting work down), and a boolean for if the processor currently has a process on it.

In order to perform this project, it was important to decide on a data structure/component to hold all the processes on the system; the process_queue. The data structure I found most convenient for this purpose was the vector. The vector has methods such as push_back() and pop_back(), which allowed it to act like a queue for FIFO, but also allowed for indexing (unlike a pure queue) to find shortest service times for SRT and search for a process that fits in a processor in scenario 2. Major vectors used:
- vector<Processor> processor_list

Stores the 4 processors; needed to iterate through them.

- vector<Process> process_queue

Stores the 50 processes.

- vector<Process> finished_vector

Stores finished processes; when they are done, they are push_back()'ed into this vector, which retains the order they were done in.

- vector<Process> arrived_queue

In scenario 4 for both algorithms, processes cannot be scheduled until they have arrived. Thus, when they arrive in the system (total time in system >= the process's arrival time) that process is placed into this queue/vector, which is then used for FIFO and SRT choosing.

## Hypothetical SRT Scenario 4

As mentioned, SRT is a pre-emptive scheduling strategy, meaning that as soon as a process arrives with a shorter remaining time, a process currently on the processor is kicked out in place of it. 

In my program, first, the process queue would be iterated through to see if any of them arrived in the system, and if so, they would be pushed onto the arrived_queue. As usual, the process with the minimum remaining time on the processors would be found, however this time along with the maximum (so that we know what process to replace/preempt). Then, the arrived queue would be iterated through to see if any of their remaining times is less than the minimum's, and if so, the maximum would be replaced with that process. Then, using that new minimum, the total system time would be incremented and the rest of the processes would decrement by that number (like the other scenarios). 

If no process arrived in the system by the time we checked, that processor would be idle until something arrived, which I represented by having that processor hold a holder_process. What tripped me up was what to do if multiple processors were empty, and not just the processor with the minimum process; do they get filled instantly when any process arrives? This was hard to implement if I wasn't going 1 cycle at a time, and constantly checking if a process had arrived.


## Diagrams
1.

![Flow diagram (1)](https://user-images.githubusercontent.com/90266389/163915314-99e16bf4-9016-4b2e-a9be-d89c8a82ba65.png)

Fig 1. Visual representation of code separation/organization as well as general flow of the program. The main method calls the whole process into motion, followed by a menu prompting the user to choose a scenario and algorithm. Depending on the scenario choice, processes and processors are created accordingly. Based on the user's choice of algorithm, either the FIFO scheduling method is called or the SRT scheduling method is called. Finally, the output each process's service time, wait time, and total time in system and the system's total turnaround time and average wait time is displayed.

2.

![Preloading](https://user-images.githubusercontent.com/90266389/164052937-7ae472a5-b063-4328-9241-93c054129cfa.png)
---
3.

![First Cycle](https://user-images.githubusercontent.com/90266389/164052957-c97dd91e-347a-4015-ad38-6669fb17272d.png)
---
4.

![Second Cycle](https://user-images.githubusercontent.com/90266389/164053022-f706d096-9f5f-48f5-ba37-103396ceb6d0.png)

---
5.

![Third Cycle](https://user-images.githubusercontent.com/90266389/164053021-4719c7b9-5789-419d-890b-fc614873e7e9.png)

Fig. 2-5. Visual representation of the main algorithm/logic behind the simulator, though this example is FIFO Scenario 1 and using example (smaller) numbers. First, 4 processes are preloaded onto the four processors at time point 4 (incurring 4 initial context switches). Then, the minimum remaining time of the processes on the processors is found, and each process's service time is subtracted by that amount. The total time of the system is incremented by the minimum process's service time. In this way, each "cycle" increments time of the system by the lowest process's service time, and the other processes are updated accordingly to match that change in cycles done. When a process is pushed onto the finished queue, its turnaround/wait times are also calculated.

In FIFO, the process chosen from the queue is the one that arrived first. In SRT, the next process is chosen based on which has the lowest service time. 

### Notes/Scenario Implementation Differences
Note that in scenario 2, a process is only put onto a processor if that processor can hold it. 

In scenario 3, process service times are modified if the processor has a lower speed than 4. For example, if a processor had a speed of 3 GHz, it would take more cycles than if the process was on a 4 GHz processor. Thus, if a process was loaded onto that processor and had an initial service time of 100, it would take ( 100 / (3/4) ) = 133 cycles to complete. If it were on a 2 GHz processor, it would take ( 100 / (2/4) ) = 200 cycles. Conversely, it would only take ( 100 / (4/4) ) = 100 cycles on a 4 GHz processor. In this way, the cycles are standardized to a 4 GHz processor. 

In scenario 4, there is a separate arrived_queue that is populated once processes arrive from the process queue, which processors take from.  