
Java Object contains following headers;
Class Pointer
Mark Word (storing gc bits, age, hashcode, lock information etc)

Following are the types of synchronization blocks:

```java
public class SynchronizedDemo {  
// Instance method: Locks the current instance  
public synchronized void instanceMethod() {  
System.out.println(Thread.currentThread().getName() + " in instance method 🔒");  
try { Thread.sleep(1000); } catch (InterruptedException e) { e.printStackTrace(); }  
}  
  
// Static method: Locks the Class object  
public static synchronized void staticMethod() {  
System.out.println(Thread.currentThread().getName() + " in static method 🔒");  
try { Thread.sleep(1000); } catch (InterruptedException e) { e.printStackTrace(); }  
}  
  
// Code block: Locks a specified object  
public void blockMethod() {  
synchronized (this) {  
System.out.println(Thread.currentThread().getName() + " in synchronized block (this) 🔒");  
try { Thread.sleep(1000); } catch (InterruptedException e) { e.printStackTrace(); }  
}  
  
synchronized (SynchronizedDemo.class) {  
System.out.println(Thread.currentThread().getName() + " in synchronized block (Class) 🔒");  
try { Thread.sleep(1000); } catch (InterruptedException e) { e.printStackTrace(); }  
}  
  
Object customLock = new Object();  
synchronized (customLock) {  
System.out.println(Thread.currentThread().getName() + " in synchronized block (custom) 🔒");  
try { Thread.sleep(1000); } catch (InterruptedException e) { e.printStackTrace(); }  
}  
}  
  
public static void main(String[] args) {  
SynchronizedDemo demo = new SynchronizedDemo();  
new Thread(demo::instanceMethod, "Thread-1").start();  
new Thread(demo::blockMethod, "Thread-2").start();  
new Thread(SynchronizedDemo::staticMethod, "Thread-3").start();  
}  
}
```


Monitors:

For synchronized block there are monitors, which are called in byte code that ensures locks are acquired and released accordingly.
```java
public class SyncBlockDemo {  
    public void syncBlock() {  
        synchronized (this) {  
            System.out.println("Inside synchronized block 📜");  
        }  
    }  
}
```
For **synchronized blocks**, the JVM inserts `monitorenter` and `monitorexit` instructions around the critical section. The code above in byte code i


```bytecode
public void syncBlock();  
Code:  
0: aload_0  
1: dup  
2: astore_1  
3: monitorenter // Acquire monitor  
4: getstatic #2 // System.out  
7: ldc #3 // "Inside synchronized block 📜"  
9: invokevirtual #4 // Print to console  
12: aload_1  
13: monitorexit // Release monitor  
14: goto 22  
17: astore_2  
18: aload_1  
19: monitorexit // Release monitor on exception  
20: aload_2  
21: athrow  
22: return```
```

For **synchronized methods**, the JVM sets the `ACC_SYNCHRONIZED` flag in the method’s access flags, implicitly acquiring and releasing the monitor for the method’s duration.

Monitor Structure:

1. Owner: the thread currently holding monitor
2. Entry Set: A queue of threads waiting to acquire the monitor
3. Wait Set: Threads that called wait() on monitor, awaiting notification.
4. Counter: Tracks the reenteraantlock acquisition


When a thread executes `monitorenter`, it attempts to become the monitor’s owner. If successful, it increments the counter. For reentrant calls, the counter increases without contention. On `monitorexit`, the counter decrements, and the monitor is released when it reaches zero.


```
[No Lock] → [Biased Lock] → [Lightweight Lock] → [Heavyweight Lock]  
↑ ↓ (Contention) ↓ (High Contention) ↓  
└─────────── Lock Released ───── Lock Released ────────┘
```

- **No Lock**: Initial state, no synchronization.
- **Biased Lock**: Single-thread access, minimal overhead.
- **Lightweight Lock**: Low contention, CAS-based.
- **Heavyweight Lock**: High contention, OS mutexes.



Microservice and Latency Improvements in Java
Trading algorithms