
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