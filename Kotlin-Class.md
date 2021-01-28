# I. Fields in Kotlin

```kotlin
 class Customer() {
  var lastPurchaseAmount: Double = 0.0
   get() = field
   set(value){
     if(value > 0){
       field = value
     }
   }
 }
```

```
1. Backing Field

```

# II. Late initialization in Kotlin

```kotlin
 interface Repository {
  fun getAll(): List<Customer>
 }

 class CustomerController(){
   lateinit var respository: Repository
   
   fun index(): String {
    return respository.getAll().toString()
   }
 }
```
