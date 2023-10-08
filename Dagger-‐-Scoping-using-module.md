<div align="center">

| `Contents` |
| ---------- |
| [Observations](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Scoping-using-module#observations) |
| [Output](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Scoping-using-module#output) |
| [Code](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Scoping-using-module#code) |

</div>

## `Observations`
* In the code below you can see an `ActivityComponent` which has a dependency of `ApplicationComponent`.
* Here, We can get instances of `ApplicationComponent` in the `ActivityComponent`.
* Now in the usage say for example it is an `activity` where we are constructing the `component`, we can just construct the `ActivityComponent` and access the instances of all the `ApplicationComponent` but we need to mention the function in `ApplicationComponent` that exposes that instance.
* Explicitly exposing the `instance` type is also a drawback because say we have a lot of instances in the parent component as a dependency,
Then we might have to explicitly expose them in the child component. This can be solved by `sub-components`.

## `Output`
```
// -------- Application loaded for the first time and we initiated component building
analyticsService reference ->206413843
analyticsService1 reference ->206413843
imageService reference ->169207152
imageService1 reference ->169207152
Injected
// -------- Application is already loaded and we initiate component building a second time
analyticsService reference ->206413843
analyticsService1 reference ->206413843
imageService reference ->169207152
imageService1 reference ->169207152
Injected
// -------- Application is already loaded but we now rotate the screen and initiate component building a third time
analyticsService reference ->206413843
analyticsService1 reference ->206413843
imageService reference ->150255858
imageService1 reference ->150255858
Injected
```

## `Code`

<div align="center">

| `Contents` |
| ---------- |
| [Scopes](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Scoping-using-module#scopes) |
| [Implementations](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Scoping-using-module#implementations) |
| [Modules](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Scoping-using-module#modules) |
| [Components](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Scoping-using-module#components) |
| [Application](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Scoping-using-module#application) |
| [Activity](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Scoping-using-module#activity) |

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
**AnalyticsService.kt**
```kotlin
class AnalyticsService {
    fun trackEvent(action:String){
        PrintUtils.printLog("Analytics service has tracked your action:-> $action")
    }
}
```
**ImageProcessingService.kt**
```kotlin
class ImageProcessingService {
    fun initiateImageProcessing(){
        PrintUtils.printLog("Image processing is initiated")
    }
}
```

### `Modules`
**AnalyticsServiceModule.kt**
```kotlin
@Module
@DisableInstallInCheck
class AnalyticsServiceModule {
    @Singleton
    @Provides
    fun provideAnalyticsService() : AnalyticsService {
        return AnalyticsService()
    }
}
```
**ImageProcessingServiceModule.kt**
```kotlin
@Module
@DisableInstallInCheck
class ImageProcessingServiceModule {
    @ActivityScope
    @Provides
    fun provideImageProcessingService() : ImageProcessingService {
        return ImageProcessingService();
    }
}
```

### `Components`
**ApplicationComponent.kt**
```kotlin
@Singleton
@Component(modules = [AnalyticsServiceModule::class])
interface ApplicationComponent {
    fun provideAnalytics() : AnalyticsService
}
```

**ActivityComponent.kt**
```kotlin
@ActivityScope
@Component(dependencies = [ApplicationComponent::class], modules = [ImageProcessingServiceModule::class])
interface ActivityComponent {

    fun provideAnalytics() : AnalyticsService
    fun provideImageProcessingService() : ImageProcessingService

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
```kotlin
class MyActivity : AppCompatActivity() {

    private lateinit var binding: ActivityCustomScopeBinding

    private lateinit var component : ActivityComponent

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityCustomScopeBinding.inflate(layoutInflater)
        setContentView(binding.root)
        setOnClickListeners();

        component =  DaggerActivityComponent.builder()
            .applicationComponent((application as DiApplication).provideApplicationComponent())
            .imageProcessingServiceModule(ImageProcessingServiceModule())
            .build()

        testReferences();
    }

    private fun setOnClickListeners() {

        binding.apply {
            initiateUsingModuleId.setOnClickListener {
                testReferences()
            }
        }
    }

    private fun testReferences() {
        val analyticsService = component.provideAnalytics()
        val analyticsService1 = component.provideAnalytics()
        val imageService = component.provideImageProcessingService()
        val imageService1 = component.provideImageProcessingService()
        PrintUtils.printLog("analyticsService reference ->" + analyticsService.hashCode().toString())
        PrintUtils.printLog("analyticsService1 reference ->" + analyticsService1.hashCode().toString())
        PrintUtils.printLog("imageService reference ->" + imageService.hashCode().toString())
        PrintUtils.printLog("imageService1 reference ->" + imageService1.hashCode().toString())
        PrintUtils.printLog("Injected")
    }

}
```

