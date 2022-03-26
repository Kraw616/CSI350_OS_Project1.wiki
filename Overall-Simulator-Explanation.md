## Data Storage Components

For FIFO, a queue is used to store the processes that need work done so that the first process that comes in is the first process to be finished.

A list is used to store the four processors, so it can be easily iterated through and indexed.

To be continued/changed...?

## Pieces of Functionality

## Code Organization

The code is broadly organized so that the processes and processors are created based on whatever scenario and algorithm the user chooses; if the user chooses scenario one, the processors (P1, P2, P3, P4) are all built identically, for example.

The Processor class has an attribute list for its current processes that is holding, as well as a maximum memory requirement. A process is only added to a processor's list if adding it would not exceed the processor's maximum memory capacity. 

## Diagrams
