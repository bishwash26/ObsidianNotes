
### @HashCode


HashCode -> distinct integer for distinct object. 
Natively it is derived from objects internal address but it doesn't necessarily represent that address.

Native implementation 
int ObjectSynchronizer::FastHashCode(Thread* thread, oop obj) {
    // get mark word
    // if no hash, generate random/derived value
    // store it in object header
    // return it
}

On overriding an hashcode, JVM would instead use to provided function as the object header. 


class Person {
	 int id;
	 String name;
}


//Good example
@hashCode {
	id.toString() + name  or ( Object.hash(id , string))
}

Using id only as a hashcode is bad example because it might cause  a lot of collission depending upon the hash function being used. 
For example if we use 
x%16 as hash function , id -> 1 and 17 would have same hash value.

### @ToString 
By default converts into className@hashCodeOfTheObject.


### @Equals 
Compares two methods for equality.
Native implementation would be obj1 == obj2, which becomes at bycode level if_acmpeq, that means having same reference. 

String.equals first compares length, and then character arrays.
Commonly equal objects are maintained to have same hash code. 

```java
@Override
public boolean equals(Object o) {
return this.id == o.id && this.name.equals(o.name)
}
return false;

}
```

### @GetClass Object

Returns the run time instance of the class object which is used to get metadata.

How does JVM maintains a class -> object relationship? 
JVM loads class  with a java.lang.Class containing methods, superclasses, field definitions, access modifiers etc, 
JVM allocates memory on heap for object with following fields: 
1. Header ->  (Mark word, class pointer )
2. Instance -> value

The class pointer then points to the java.lang.Class that represents a person. 

Since, it always needs to know the runtime value of the .class file, @GetClass method is declared final and hence cannot be overriden.

### @Finalize
A method called just before the execution of garbage collection when the object is actually being freed from the memory. It is used to free up any resources like open sockets, ports, files etc. It is deprecated since Java 9 for being error prone  and instead preferrable is Cleaner API
```java
Cleaner cleaner = Cleaner.create();
class Resource {
    Resource() {
        cleaner.register(this, () -> System.out.println("Cleaning up"));
    }
}
```

### Object Structure 
An object 