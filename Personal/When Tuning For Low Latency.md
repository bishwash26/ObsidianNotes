
### Language Level Consideration

#### 1. Minimize Garbage Collection
-> Opt for primitive types
-> Reuse objects through object pooling.
-> Short Scoped methods
-> Off heap memory like bytebuffer

#### 2. Concurrency:
1. Concurrent/Lock free data structures
2. Use of volatile variables instead of locks
3. Minimize synchronization
4. Pin hot threads to OS core
5. Thread spinning vs thread blocking

#### 3. Data Structure
1. Using Array or pre defined structures

### JVM Tuning
#### Garbage collectors
1. Prefer low-pause collectors
2. Minimize heap fragmentation by sizing Eden and survivor space accordingly

#### JIT Complication
1. Consider AOT compilation for ciritical sections
2. Warm up critical methods to allow for JIT to optimize them.

#### JVM Flag
-> -XX+UseLargePages
-> 
