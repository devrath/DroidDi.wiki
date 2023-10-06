<div align="center">

| `Contents` |
| ---------- |
| [Observations](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Scoping,-normal-example-using-singleton#observations) |
| [Output](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Scoping,-normal-example-using-singleton#output) |
| [Code](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Scoping,-normal-example-using-singleton#code) |

</div>

### `Observations`


### `Output`
```
// ----> When the Screen is first loaded
connInterface1 reference---> 226246109
connInterface1 reference---> 226246109
// ----> App Screen is rotated and 
connInterface1 reference---> 8298091
connInterface1 reference---> 8298091
```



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
### `Scopes`
**ApplicationScope.kt**
```kotlin
@Scope
@MustBeDocumented
@Retention(AnnotationRetention.RUNTIME)
annotation class ApplicationScope
```

### `Modules`
**HttpConnectionModule.kt**
```kotlin
@Module
@DisableInstallInCheck
class HttpConnectionModule {
    @Provides
    fun provideHttpConnection() : Connection { return HttpConnection() }
}
```
**HttpConnectionModule.kt**
```kotlin
@Module
@DisableInstallInCheck
class HttpsConnectionModule {
    @ApplicationScope
    @Provides
    fun provideHttpsConnection() : Connection { return HttpsConnection() }
}
```

### `Components`
**ConnectionComponent.kt**
```kotlin
@ApplicationScope
@Component(modules = [HttpsConnectionModule::class])
interface ConnectionComponent {
    fun inject(activity: IntroScopeDemoActivity)
    fun provideHttpsConnection() : HttpsConnection
}
```

### `Activity`
```kotlin
class IntroScopeDemoActivity : AppCompatActivity() {

    @Inject lateinit var connInterface1 : Connection
    @Inject lateinit var connInterface2 : Connection

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_intro_scope_demo)

        val comp = DaggerConnectionComponent.builder().build()
        comp.inject(this@IntroScopeDemoActivity)

        PrintUtils.printLog("connInterface1 reference---> "+connInterface1.hashCode().toString())
        PrintUtils.printLog("connInterface1 reference---> "+connInterface2.hashCode().toString())

    }
}
```
