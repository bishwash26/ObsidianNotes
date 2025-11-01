
Association -> when object need to know about the existance of another object. 
For example: A student learns from teacher.
A teacher teaches student.

Aggregation: If a class contains other classes for logical grouping without lifecycle ownership.
A department contains list of teachers. 
-> the subpart can exists without whole part. For example without a department teachers can still exist independently.

Department  *has* teachers


Composition -> If a class contains other classes with lifecycle ownership.
House and rooms: Rooms cannot exist without house. 
House *contains* rooms

```
prefer composition over inheritence
```


Depenendency -> Where calss A uses class B to perform a task, not to store or own.
Chef is dependant on Knife class but it doesn't owns or stores knife.


DRY -> Don't repeat yourself (common validation logic etc)
YAGNI -> implement things when you actually need to.
KISS -> keep it simple, stupid.


SOLID principles 

Single Responsibility -> A class should do one thing only

Here a userManager is doing a lot of things like authenticate, update_user_profile etc (Violates SRP)
![[Pasted image 20251027193949.png]]

Each class doing one thing. 
![[Pasted image 20251027194039.png]]

### Open Close Principle
A software should be open for addition but closed for modification

Bad example: Here if we want to add new shape triangle we would have to modify the logic of calculate_area
![[Pasted image 20251027194202.png]]

![[Pasted image 20251027194256.png]]

### Liskov Substitution Principle

Instances of derived class can be used wherever base class are expected.

![[Pasted image 20251027194459.png]]


![[Pasted image 20251027194520.png]]

### Interface Segregation Principle (ISP)

Avoiding creation of fat or bloated interfaces with method that are not needed.
Instead prefer for more specific smaller method methods.

![[Pasted image 20251027194703.png]]

Here any media player would have to implement everything, for example a radio wouldn't need play_video or adjust_video_brightness etc.

![[Pasted image 20251027194757.png]]

![[Pasted image 20251027194836.png]]

### Depenedency Inversion

A class should not depend upon a specific class rather than an abstraction.
Here email service is directly dependant on the gmail client.


![[Pasted image 20251027195002.png]]


![[Pasted image 20251027195047.png]]

