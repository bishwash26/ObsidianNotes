
Works in two phases -> Mark (identifies unused object) and sweep(removes objects identified in mark phase)

How does it work? 
Takes any object and then find the class of the object, all the object references of that class by DFS or BFS. 
Keep on doing this until all the objects are marked. 
Remove the unmarked object.


### Type of Garbage Collector

#### Serial Garbage Collector: 
Freezes all application threads and does marks and sweep, very bad in performance 
Need to freeze application threads to ensure no new objects are created. 
Only one thread.

#### Parallel Garbage Collector
Uses multiple threads for garbage collection making the process faster, similar to serial garbage collector.

#### Concurrent Mark and Sweep
Mark the objects directly reachable from the root. Then walk the object graph and mark everything
-> Remark the garbage collector at second phase (stop the application)
Sweep the marked garbage collection

#### G1 Garbage collector  (Garbage First)
Divides heap into multiple blocks according to memory and then scan parallely to these blocks. On sweep stage select the region with the most grabage objects and prioritise them and then move accordingly until the timeout hits.

#### Z Garbage Collector

Three phases

1. Marking: 
First Stop the world phase where root references are marked.
->Second phase traverse the object graph and mark the references
-> Third phase, stop the world phase  for some edge cases like weak references

2. Reference coloring




### Generation of Garbage Collection

![[Pasted image 20250907155702.png]]

Once the eden space is full, a minor garbage collection takes place. During this phase the marked objects are moved to survivor space. 
Next time when eden space becomes full the S0 space since has been already occupied, all the makred objects from eden and S0 are moved to S1. 
On subsequent cycle they alternate between spaces from S0 -> S1 and S1 -> S0. Each survivor object has a age counter, to check if they are eligible to old generation.

Garbage collection of eden and survivor space are called minor garbage collection.


#### Old Generation

Repo of long lived object after certain age threshold. This garbage collection takes more time than that of survivor and young generation and is called major garbage collection.

#### Permanent Generation
The permanent generation are initially populated by the JVM with metadata that represents the classes and methods of the application runtime. Sometimes there is a garbage collection in this space called full garbage collection.