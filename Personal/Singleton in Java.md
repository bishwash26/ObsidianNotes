Basic singleton
```java
class Singleton {
private static Singleton instance = null;
private Singleton(){};
public static Singleton getInstance() {
	if (instance == null) {
		instance = new Singleton();
	}
	return instance;

}
}
```
``
Problem? When multiple threads are operating multiple objects would be created

Locking mechanism

```java
class Singleton {
private static Singleton instance = null;
	private Singleton() {
	}


	public static synchronized getInstance() {
		if (instance == null) {
			instance = new DclSingleTon();
		}
		return instance;
	}
}
```

Problem: while it is thread safe, we need to employ unnecessary lock to check presence of an object. 

Solution -> Double lock


```java
class Singleton {
private static Singleton instance = null;
	private Singleton() {
	}


	public static Singleton getInstance() {
		if (instance == null) {
			synchronized (Singleton.class) {
				if (instance == null) {
					instance = new DclSingleTon();
				}
			}
		}
		return instance;
	}
}
```

if we actually need object creation then only aquire a lock.

Eager initialization 

initialize things statically.

```java
class EagerSingleton {
    // The single instance, created immediately
    private static final EagerSingleton instance = new EagerSingleton();

    private EagerSingleton() {}

    public static EagerSingleton getInstance() {
        return instance;
    }
}
```


Volatile key word:
Means an indication to the compiler to not cache the value and read from the main memory itself. However multiple threads can operate on this thus ensuring that there is no atomicity. It still ensures that all the instances get fresh value: visibility.
