
## I. Generic Constraints

```kotlin
open class Entity(val id: Int){

}
```
1. Using Upper Bounce Constraints

```kotlin
class Repository<T: Entity> {
  fun save(entity: T){
    if(entity.id != 0){
      //Do something
    }
  }
}
```
2. Using Multi Upper Bounce Constraints

```kotlin
class Repository<T> where T: Entity, T: Serializable {
  fun save(entity: T){
    if(entity.id != 0){
      //Do something
    }
  }
}

```

# II. Generics and Invariance

1. Types and subtypes

```
open class Person

class Employee: Person()

fun operate(person: Array<Person>)

** invalid because

fun operate(Array<Employee>)

Array<Employee> is NOT a subtype of Array<Person>

** Why ?

fun operate(person: Array<Person>)
* What does operate do?
* Does it read only values?
* Does it write values?

What if we pass an array of Employee and it adds a Person to it?

```

==> Using Invariant types to solve problem

* Given Employee and Person where Employee is subtype of Person
* If Array<Employee> is not a subtypes of Array<Person>
* Array<Person> is not subtypes of Array<Employee>

# III. Covariance in Kotlin

* Value are passed out

```Kotlin
interface ReadOnlyRep<out T> {
  fun getId(id: Int): T
  fun getAll(): List<T>
}
```

# IV. Contra Variance in Kotlin

```
Structure<T> is contra variant when

* Employee is a subtype of Person and Structure<Person> is subtype of Structure<Employee>
* Values are passed in
```
```kotlin

interface WriteOnlyRep<in T> {
  fun save(obj: T)
  fun saveAll(list: List<T>)
}

```

Types Projections Summary
* Kotlin uses Declaration-Site variance
 ```
  in and out modifiers on the declaration

  class List<out T> {}
 ```
* Java uses Use-Site Variance
 ```
 modifiers on the call
 
 add<T extends List> {}
 ```



