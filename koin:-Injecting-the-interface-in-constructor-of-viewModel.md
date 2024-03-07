## `Interface as Service`
```kotlin
interface HelloService {
    fun doSomething(): String
}
```

## `Implementation of Service`
```kotlin
class HelloServiceImpl : HelloService {

    override fun doSomething(): String {
        return "Hello Service, Koin!"
    }

}
```

## `Kotlin Module`
```kotlin
val viewModelModules = module {
    viewModel { VariableInjectionVm(get()) }
}
```

## `ViewModel`
```kotlin
class VariableInjectionVm(
    private val helloService: HelloService
) : ViewModel() {
    fun demo(): String {
        return helloService.doSomething()
    }
}
```

