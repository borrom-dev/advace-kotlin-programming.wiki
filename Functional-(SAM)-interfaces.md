
# I. Functional Interface (SAM)
* An interface with only one abstract method is called a functional interfaces, or a Single Abstract Method (SAM) interface. The functional interface can have several members but only one abstract member.

```kotlin
 fun interface Runnable {
   fun invoke()
 }
```

So instead of creating a class that implements a functional interface manually, you can use a lambda expression. With a SAM conversion, Kotlin can convert any lambda expression whose signature matches the signature of the interfaces's single method into an instance of a class that implements the interface.

```kotlin
 fun interface IntPredicate {
  fun accept(i: Int): Boolean
 }
```

** Without SAM

```kotlin
 val isEven = object: IntPredicate {
   override fun accept(i: Int) : Boolean {
     return i % 2 == 0
   }
 }
```
** Using SAM

```kotlin
val isEven = IntPredicate { i % 2 == 0}

```

# II. Functional interfaces vs. Type alias

Functional interfaces and types aliases serve different purposes. Type aliases are just names for existing types - they don't create a new type, while functional interfaces do.

Type alias can have only one member, while functional interfaces can have multiple none-abstract members and one abstract member. Functional interfaces can also implement and extend other interfaces. 
