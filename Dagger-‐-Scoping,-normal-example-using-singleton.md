<div align="center">

| `Contents` |
| ---------- |
| [Observations](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Scoping,-normal-example-using-singleton#observations) |
| [Output](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Scoping,-normal-example-using-singleton#output) |
| [Code](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Scoping,-normal-example-using-singleton#code) |

</div>

### `Observations`


### `Output`


### `Code`

<div align="center">

| `Contents` |
| ---------- |
| [implementations](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Scoping,-normal-example-using-singleton#implementations) |
| [Scopes]() |
| [Modules](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Scoping,-normal-example-using-singleton#modules) |
| [Components](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Scoping,-normal-example-using-singleton#components) |
| [Activity](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Scoping,-normal-example-using-singleton#activity) |

</div>

### `implementations`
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
**HttpsConnection.kt**
```kotlin
class HttpsConnection @Inject constructor(): Connection {
    override fun connect(endpoint: String) {
        PrintUtils.printLog("HttpsConnection made")
    }
}
```
**NetworkLibrary.kt**
```kotlin
class NetworkLibrary @Inject constructor( val connection: Connection) {
    fun initilizeNetworkLibrary() {
        connection.connect("www.client.com")
        PrintUtils.printLog("Network library is initialized")
    }
}
```





### `Modules`


### `Components`


### `Activity`
