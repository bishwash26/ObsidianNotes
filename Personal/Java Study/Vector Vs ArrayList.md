
| Array List                                                           | Vector                                                             |
| -------------------------------------------------------------------- | ------------------------------------------------------------------ |
| Not synchronized                                                     | Synchronized                                                       |
| on reaching their capacity the size increases by half of it's length | On reaching the capacity the size increases by twice it's capacity |
| Faster                                                               | Slower due to synchronization                                      |

How does arrayList handles concurrency?
It doesn't and can give array out of bound exception. 
The solution? CopyOnWriteArrayList -> 
-> Every reads are unsynchronized
-> Every write the copy of array in made, changes are made there and the array would start pointing new array.
-> writes are synchronized with locks.
```java
lock.lock();
try {
    Object[] oldArray = array;
    Object[] newArray = Arrays.copyOf(oldArray, oldArray.length + 1);
    newArray[oldArray.length] = element;
    array = newArray;  // Atomic switch
} finally {
    lock.unlock();
}
```

Expensive writes and cheap reads. 