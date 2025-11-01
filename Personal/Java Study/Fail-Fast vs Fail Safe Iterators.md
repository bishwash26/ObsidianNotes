
Fail Fast -> abort the operation as fast as possible failures are detected.
Fail Safe -> Don't abort the system. Try to avoid raising failures as much as possible.

The data-structure maintains a value called modCount, to know if there is a structural modifications made that might cause the current operation to give incorrect result.

### Fail fast: 
When iterating on each next() call, the current value of modCount is comprared with initial value. If there is a mismatch, it throws ConcurrentModificationException

```java
Iterator<Integer> iterator = numbers.iterator(); 
while (iterator.hasNext()) { 
	if (iterator.next() == 30) { 
	iterator.remove(); // ok! //iterator.remove are safe operations 
	} 
} 
iterator = numbers.iterator(); 
while (iterator.hasNext()) { 
	if (iterator.next() == 40) { 
		numbers.remove(2); // exception 
		} 
	}
}
 
```


### Fail Safe
Fail-Safe iterators favor lack of failures over the inconvenience of exception handling.

Those iterators create a clone of the actual _Collection_ and iterate over it. If any modification happens after the iterator is created, the copy still remains untouched. Hence, these _Iterators_ continue looping over the _Collection_ even if it’s modified.

However it doesn't guarentee to return updated data from collection since it's working on a clone.
-> Adds extra overhead of copying of the collection.

