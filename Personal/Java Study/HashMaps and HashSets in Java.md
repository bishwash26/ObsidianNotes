

### Load Factor
Load Factor -> Number of Elements / Number of Buckets (capacity)
If the loadFactor is .75 and capacity is 16 then threshold would be 12. 
Which means if the element contains 12 elements then the capacity is doubled and and elements are rehashed. 

If the load Factor is too high -> 1. 
Then at a large number of collision, there might be n number of entries in a bucket causing search to O(n) rather than O(1), hence defeating the purpose.

If the load factor is too low -> 0.25
Then at minimum collision too there would be a lot of rehashing going on hence decreasing the overall performance.


### HashMap
Uses hashtables internally which is an array and single linked list. 

Buckets are initilized as 16 entries.
Now each hash code would be computed with: hCode & (n-1) -> effectively masking the last bits so that we would always have a value less than 16. 
Another alternative is % but it is much slower.


### Implementation of a HashMap
```Java
import java.util.LinkedList;

  

public class MyHashMap<K, V> {

  

//Initiailization with a default key
private static final int DEFAULT_CAPACITY = 16;

private LinkedList<Entry<K, V>>[] buckets;

private int size;

  

public MyHashMap() {

buckets = new LinkedList[DEFAULT_CAPACITY];

size = 0;

for (int i=0;i<DEFAULT_CAPACITY;i++) {

buckets[i] = new LinkedList<Entry<K, V>>();

}

}

  

private class Entry<K, V> {

K key;

V value;

public Entry(K key, V value) {

this.key = key;

this.value = value;

}

}

  

private int getBucketIndex(K key) {

return Math.abs(key.hashCode()) & (buckets.length-1);

}

  

public Entry<K,V> findKey(LinkedList<Entry<K,V>> ll, K k) {

for (Entry<K,V> entry: ll) {

if (entry.key.equals(k)) {

return entry;

}

}

return null;

}

  
  

public void add(K key, V value) {

int index = getBucketIndex(key);

LinkedList<Entry<K,V>> indexList = buckets[index];

Entry<K,V> currentEntry = new Entry(key, value);

if (!indexList.contains(currentEntry)) {

indexList.addLast(currentEntry);

size++;

}

}

  

public boolean contains(K key) {

int index = getBucketIndex(key);

LinkedList<Entry<K,V>> indexList = buckets[index];

return (findKey(indexList, key)!=null);

}

  

public V get(K key) {

int index = getBucketIndex(key);

LinkedList<Entry<K,V>> indexList = buckets[index];

Entry<K,V> entry = findKey(indexList, key);

if (entry !=null) {

return entry.value;

}

return null;

}

  

public V put(K key, V value) {

int index = getBucketIndex(key);

LinkedList<Entry<K,V>> indexList = buckets[index];

Entry<K,V> currentEntry = new Entry(key, value);

Entry<K,V> targetKey = findKey(indexList, key);

if (targetKey != null) {

indexList.remove(targetKey);

indexList.add(currentEntry);

} else {

indexList.add(currentEntry);

size++;

}

return value;

}

  

public int getSize() {

return this.size;

}

  

public void remove(K key) {

int index = getBucketIndex(key);

LinkedList<Entry<K,V>> indexList = buckets[index];

Entry<K,V> targetKey = findKey(indexList, key);

if (targetKey!=null) {

indexList.remove(targetKey);

this.size--;

}

}

  
  

public static void main(String[] args) {

MyHashMap<String, Integer> map = new MyHashMap<>();

map.put("apple", 1);

map.put("banana", 2);

map.put("cherry", 3);

  

System.out.println("Value for apple: " + map.get("apple")); // Output: 1

System.out.println("Value for grape: " + map.get("grape")); // Output: null

  

map.put("apple", 10); // Update value

System.out.println("Updated value for apple: " + map.get("apple")); // Output: 10

  

map.remove("banana");

System.out.println("Value for banana after removal: " + map.get("banana")); // Output: null

System.out.println("Map size: " + map.getSize()); // Output: 2

}

}
```


### HashSets and TreeSets
HashSets are essentially hashmaps with values discarded similar implementation. 
TreeSet  ->  (Self Balancing Binary Search Tree)
-> Treesets don't allow null values
Performance of O(logn).
-> TreeSet maintain sortedOrder, unlike HashSets.


### LinkedHashMap
It's basically hashmap with extra pointers: before and after, essentially making it  a doubly linkedList.

LRU Cache is implemented using LinkedHashMap

### LRU Cache

We’ll follow two steps after a cache miss occurs:
1. Add a new element in front of the list.
2. Add a new entry in _HashMap_ and refer to the head of the list.

And, we’ll do two steps after a cache hit:
3. Remove the hit element and add it in front of the list.
4. Update _HashMap_ with a new reference to the front of the list.

#### Implemenation
```java
import java.util.HashMap;

  

public class LRUCache<K,V> {

private int size;

private HashMap<K, Entry<K,V>> hashMap;

private int capacity;

private int DEFAULT_SIZE = 10;

private Entry<K,V> head;

private Entry<K,V> tail;

  

private class Entry<K,V> {

K k;

V v;

Entry next;

Entry prev;

Entry(K key, V value) {

this.k = key;

this.v = value;

this.next = null;

this.prev = null;

}

};

  

public LRUCache() {

this(10);

}

  

public LRUCache(int size) {

this.size = 0;

this.capacity = size;

this.head = null;

this.tail = null;

this.hashMap = new HashMap();

}

  

private void removeLastElement() {

if (tail == null)

return;

Entry<K,V> lastElement = tail;

tail = lastElement.prev;

if (tail != null) {

tail.next = null;

} else {

head = null;

}

hashMap.remove(lastElement.k);

size--;

}

  

private void addNewElement(Entry<K,V> entry) {

entry.next = head;

entry.prev = null;

if (head !=null) {

head.prev = entry;

}

head = entry;

if (tail == null) {

tail = entry;

}

}

  

public boolean set(K key, V value) {

Entry<K,V> target = new Entry(key, value);

if (hashMap.get(key) != null) {

Entry<K,V> existingObj = hashMap.get(key);

if (existingObj.next != null) {

existingObj.next.prev = existingObj.prev;

}

if (existingObj.prev != null) {

existingObj.prev.next = existingObj.next;

}

hashMap.put(key, target);

addNewElement(target);

return true;

} else {

System.out.println("The size of the cache is"+size);

if (size == capacity) {

removeLastElement();

}

hashMap.put(key, target);

addNewElement(target);

size++;

return true;

}

}

  

public V get(K key) {

if (hashMap.get(key)!=null) {

Entry<K,V> existingObj = hashMap.get(key);

if (existingObj.next!= null) {

existingObj.next.prev = existingObj.prev;

}

if (existingObj.prev != null) {

existingObj.prev.next = existingObj.next;

}

addNewElement(existingObj);

return existingObj.v;

} else {

return null;

}

}

  

public int size() {

return size;

}

  

public boolean isEmpty() {

return size ==0;

}

  

public void clear() {

hashMap.clear();

}

  

public static void main(String[] args) {

LRUCache<String,String> lruCache = new LRUCache<String, String>(3);

lruCache.set("1","test1");

lruCache.set("2","test2");

lruCache.set("3","test3");

System.out.println("The value of 1 is "+ lruCache.get("1"));

System.out.println("The value of 2 is " + lruCache.get("2"));

System.out.println("The value of 3 is " + lruCache.get("3"));

lruCache.set("4", "test4");

System.out.println("The value of 4 is "+ lruCache.get("4"));

System.out.println("The value of 1 is "+ lruCache.get("1"));

}

}
```



| Synchronized HashMap        | Concurrent HashMap                |
| --------------------------- | --------------------------------- |
| Lock in the whole hashtable | Lock in the only impacting bucket |
| Performance in-efficient    | Performance efficient             |
|                             |                                   |
