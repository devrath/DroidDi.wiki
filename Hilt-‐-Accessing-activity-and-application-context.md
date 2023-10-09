## `Accessing application context`

### `Using qualifiers`
```kotlin
class AnalyticsService @Inject constructor( @ApplicationContext cxt : Context ){
  // ---
}
```

### `Without using qualifiers`
```kotlin
class AnalyticsService @Inject constructor(  application : Application){
  // ---
}
```


## `Accessing activity context`

### `Using qualifiers`
```kotlin
class AnalyticsService @Inject constructor( @ActivityContext cxt : Context ){
  // --- 
}
```

### `Without using qualifiers`
```kotlin
class AnalyticsService @Inject constructor(  activity : FragmentActivity){
  // ---
}
```