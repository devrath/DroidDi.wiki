<div align="center">

| `Contents` |
| ---------- |
| [Observations](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Scoping-using-component-factory#observations) |
| [Output](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Scoping-using-component-factory#output) |
| [Code](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Scoping-using-component-factory#code) |

</div>

## `Observations`

## `Output`
```
// ------> When the activity is loaded for the first time and we create the component
CustomGson class invoked
CustomOkHttp class invoked
Injected
Custom retrofit initiate method is invoked!
serializer INSTANCE -> 101118678
networkCore INSTANCE -> 108448087
analyticsService INSTANCE- > 37121092
Analytics service has tracked your action:-> RETROFIT
retrofit INSTANCE- > 113312045
Retrofit called
// ------> We rotate the device and recreate the same component for the second time
CustomGson class invoked
CustomOkHttp class invoked
Injected
Custom retrofit initiate method is invoked!
serializer INSTANCE -> 229050113
networkCore INSTANCE -> 424358
analyticsService INSTANCE- > 37121092
Analytics service has tracked your action:-> RETROFIT
retrofit INSTANCE- > 137793511
Retrofit called
// ------> Now we just recreate the component for the third time
CustomGson class invoked
CustomOkHttp class invoked
Injected
Custom retrofit initiate method is invoked!
serializer INSTANCE -> 185633330
networkCore INSTANCE -> 80888707
analyticsService INSTANCE- > 37121092
Analytics service has tracked your action:-> RETROFIT
retrofit INSTANCE- > 141220096
Retrofit called
```

## `Code`

<div align="center">

| `Contents` |
| ---------- |
| [Scopes](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Scoping-using-component-factory#scopes) |
| [Implementations](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Scoping-using-component-factory#implementations) |
| [Modules](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Scoping-using-component-factory#modules) |
| [Components](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Scoping-using-component-factory#components) |
| [Application](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Scoping-using-component-factory#application) |
| [Activity](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Scoping-using-component-factory#activity) |

</div>

### `Scopes`
**ActivityScope.kt**
```kotlin
@Scope
@MustBeDocumented
@Retention(AnnotationRetention.RUNTIME)
annotation class ActivityScope
```

### `Implementations`
**Logger.kt**
```kotlin
interface Logger {
    fun print(message:String)
}
```
**CustomLogger.kt**
```kotlin
class CustomLogger @Inject constructor() : Logger{
    override fun print(message: String) {
        PrintUtils.printLog(message)
    }
}
```
**TimberLogger.kt**
```kotlin
class TimberLogger {
    fun print(message: String) {
        PrintUtils.printLog(message)
    }
}
```
**CustomGson.kt**
```kotlin
class CustomGson @Inject constructor() {
    init { PrintUtils.printLog("CustomGson class invoked") }
}
```
**CustomOkHttp.kt**
```kotlin
class CustomOkHttp @Inject constructor(){
    init { PrintUtils.printLog("CustomOkHttp class invoked") }
}
```
**CustomRetrofit.kt**
```kotlin
@ActivityScope
class CustomRetrofit @Inject constructor(
    private val serializer : CustomGson,
    private val networkCore : CustomOkHttp,
    private val analyticsService: AnalyticsService
){
    fun initiateRetrofit() {
        PrintUtils.printLog("Custom retrofit initiate method is invoked!")
        PrintUtils.printLog("serializer INSTANCE -> ${serializer.hashCode()}")
        PrintUtils.printLog("networkCore INSTANCE -> ${networkCore.hashCode()}")
        PrintUtils.printLog("analyticsService INSTANCE- > ${analyticsService.hashCode()}")
        analyticsService.trackEvent("RETROFIT")
    }
}
```

### `Modules`
**CustomLoggerModule.kt**
```kotlin
@Module
@DisableInstallInCheck
abstract class CustomLoggerModule {
    @Binds
    abstract fun provideTimberLogger(logger : CustomLogger): Logger

}
```
**CustomRetrofitModule.kt**
```kotlin
@Module
@DisableInstallInCheck
class CustomRetrofitModule {
    @ActivityScope
    @Provides
    fun providesRetrofit(
        serializer : CustomGson, networkCore : CustomOkHttp,
        analyticsService: AnalyticsService
    ) : CustomRetrofit {
        return CustomRetrofit(serializer,networkCore,analyticsService)
    }
}
```
**TimberLoggerModule.kt**
```kotlin
@Module
@DisableInstallInCheck
class TimberLoggerModule {
    @Provides
    fun provideTimberLogger(): TimberLogger{
        return TimberLogger()
    }
}
```

### `Components`
**NetworkComponent.kt**
```kotlin
@ActivityScope
@Component(
    dependencies = [ApplicationComponent::class],
    modules = [
        CustomRetrofitModule::class,
        TimberLoggerModule::class,
        CustomLoggerModule::class
    ]
)
interface NetworkComponent {

    fun inject(activity : CustomScopeActivity)

    @Component.Factory
    interface Factory {
        fun create(
            applicationComponent: ApplicationComponent
        ) : NetworkComponent
    }

}
```

### `Application`
**DiApplication.kt**
```kotlin
@HiltAndroidApp
class DiApplication : Application() {

    private lateinit var connComp : ConnectionComponent

    override fun onCreate() {
        super.onCreate()
        connComp = DaggerConnectionComponent.builder().build()
    }

    fun provideApplicationComponent(): ApplicationComponent { return appComponent }
}
```

### `Activity`
**MyActivity.kt**
```kotlin
class CustomScopeActivity : AppCompatActivity() {

    private lateinit var binding: ActivityCustomScopeBinding

    @Inject lateinit var retrofit : CustomRetrofit

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityCustomScopeBinding.inflate(layoutInflater)
        setContentView(binding.root)
        setOnClickListeners();
    }

    private fun setOnClickListeners() {

        binding.apply {

            initiateUsingComponentBuilderId.setOnClickListener {
                val component = DaggerNetworkComponent.factory()
                    .create((application as DiApplication).provideApplicationComponent())
                    .inject(this@CustomScopeActivity)
                PrintUtils.printLog("Injected")
                retrofit.initiateRetrofit()
                PrintUtils.printLog("retrofit INSTANCE- > ${retrofit.hashCode()}")
                PrintUtils.printLog("Retrofit called")
            }
        }
    }
}
```

