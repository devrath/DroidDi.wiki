<div align="center">

| `Contents` |
| -------- |
| [Observations](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-When-to-use-@provides-and-when-to-use-@binds#observations) |
| [Implementations](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-When-to-use-@provides-and-when-to-use-@binds#implementations) |
| [Components](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-When-to-use-@provides-and-when-to-use-@binds#components) | 
| [Example for @Module](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-When-to-use-@provides-and-when-to-use-@binds#example-for-module) |
| [Example for @binds](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-When-to-use-@provides-and-when-to-use-@binds#example-for-binds) |
| [Pictorial representation](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-When-to-use-@provides-and-when-to-use-@binds#pictorial-representation) |

</div>

## `Observations`
* From the code written there is not much change but change exists in the generated code basically the number of lines in factory classes
* If you have just a few modules it does not matter but if you have thousands of modules the no of lines that are generated does matter
* Usually we use @binds when an interface comes into play and we are returning an interface and the implementation we pass in the parameter of the function in the module class function also here we need to note the implementation class must have a `@Inject` annotation added to it other-wise the dagger will not know how to create an object for the implementation.

## `Implementations`
**Connection.kt**
```kotlin
interface Connection {
    fun connect(endpoint:String)
}
```
**HttpConnection.kt**
```kotlin
class HttpConnection @Inject constructor() : Connection {
    override fun connect(endpoint: String) {
        PrintUtils.printLog("HttpConnection made")
    }
}
```

## `Components`
**ConnectionComponent.kt**
```kotlin
@Component(modules = [HttpsConnectionModule::class])
interface ConnectionComponent {
    fun provideHttpsConnection() : HttpsConnection
}
```

## `Example for @Module`
```kotlin
@Module
@DisableInstallInCheck
class HttpConnectionModule {
    @Provides
    fun provideHttpConnection() : Connection {
        return HttpConnection()
    }
}
```

## `Example for @binds`
```kotlin
@Module
@DisableInstallInCheck
abstract class HttpConnectionModule {
    @Binds
    abstract fun provideHttpConnection(connection: HttpConnection) : Connection
}
```

## `Pictorial representation`
<div align="center">

![Untitled](https://github.com/devrath/DroidDi/assets/1456191/1bb35a21-e351-4ac5-aba6-88acb42f1281)

</div>

