
## Creational Design Pattern

Dealing with how an object is created: 

### Singleton Deisign Pattern

One instance for each, used multiple times.
```java
class SingleTon {
	private static SingleTon singleTon;
	
	private SingleTon() {}
	
	public static  getInstance() {
	
	if (sinleTon == null) {
		synchronized (SingleTon.class) {
			if (singleTon == null) {
				singleTon = new SingleTon();
			}
		}
	}
		return sinleTon;
	}

}
```

[[Singleton in Java]]

### Factory Method Design Pattern

https://algomaster.io/learn/lld/factory-method

### Abstract Factory Design Pattern
https://algomaster.io/learn/lld/abstract-factory


### Builder
- An object requires **many optional fields**, and not all of them are needed every time.
- Avoid telescoping constructors. 
- Object construction would take place in multiple stpes.
https://algomaster.io/learn/lld/builder

### Prototype Design Pattern
https://algomaster.io/learn/lld/prototype

