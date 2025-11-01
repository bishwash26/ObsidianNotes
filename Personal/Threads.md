Life Cycle of a thread
![[Pasted image 20250912005705.png]]

blocked -> trying to acquire locks but lock is aquired by another thread -> When a thread tries to enter a synchronized block which already another thread is working upon.

waiting -> calls wait or join method, will move to runnable when other threads notify the same. When object.wait() is called and notify and notifyAll() will be called to wake up.

synchronized (lock) {
	lock.wait();
}

timed-waiting : when the thread calls a method in time-out parameter.


### Thread affinity
Locking  threads to a specific CPU core. With this rather than allowing the os to schedule we will be benefitting from cahing since all data would be present in register cache -> minimizing cache thrashing.

