
Once a steam is created the original value is not impacted thus allowing creation of multiple instances from of same source.

Arrays.asList("abc1", "abc2", "abc3").stream().filter(element -> element.contains("3")).map(element-> element.toUpperCase())


Collect Method
```java
List<String> collectorCollection = productList.stream().map(Product::getName).collect(Collectors.toList());
```

Joining
```java
String listToString = productList.stream().map(Product::getName) .collect(Collectors.joining(", ", "[", "]"));
```

Averaging Int 
```java
double averagePrice = productList.stream().collect(Collectors.averagingInt(Product::getPrice))

int summingPrice = productList.stream() .collect(Collectors.summingInt(Product::getPrice));

```


Iterating  over a map

```java
for (Map.entry<String, String> entry : map.entrySet()) {
	System.out.println(entry.getKey() + "/" + entry.getValue());
}
```