<div align="center">

| `Contents` |
| ---------- |
| [Observations](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Using-sub%E2%80%90components-with-the-builder-way#observations) |
| [Output](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Using-sub%E2%80%90components-with-the-builder-way#output) |
| [Code](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Using-sub%E2%80%90components-with-the-builder-way#code) |

</div>

## `Observations`

## `Output`
```
Phone is started for the user Superman
```

## `Code`

<div align="center">

| `Contents` |
| ---------- |
| [Scopes](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Using-sub%E2%80%90components-with-the-builder-way#scopes) |
| [Implementations](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Using-sub%E2%80%90components-with-the-builder-way#implementations) |
| [Modules](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Using-sub%E2%80%90components-with-the-builder-way#modules) |
| [Components](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Using-sub%E2%80%90components-with-the-builder-way#components) |
| [Application](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Using-sub%E2%80%90components-with-the-builder-way#application) |
| [Activity](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Using-sub%E2%80%90components-with-the-builder-way#activity) |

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
**Battery.kt**
```kotlin
class Battery @Inject constructor() {
    fun charging(){
        PrintUtils.printLog("Battery is charging !")
    }
}
```
**Screen.kt**
```kotlin
class Screen @Inject constructor() {
    fun displayInformation(){
        PrintUtils.printLog("Screen is displayed !")
    }
}
```
**Phone.kt**
```kotlin
class Phone @Inject constructor(
    val battery: Battery, val screen: Screen, val user : User
) {
    fun startPhone(){
        PrintUtils.printLog("Phone is started for the user ${user.name}")
    }
}
```
**User.kt**
```kotlin
data class User(val name:String)
```

### `Modules`
**PhoneModule.kt**
```kotlin
@Module
@DisableInstallInCheck
class PhoneModule {
    @ActivityScope
    @Provides
    fun providePhone(battery: Battery, screen: Screen, user: User) : Phone {
        return Phone(battery,screen,user)
    }
}
```
**UserModule.kt**
```kotlin
@Module
@DisableInstallInCheck
class UserModule {
    @Singleton
    @Provides
    fun provideUser() : User {
        return User(name = "Superman")
    }
}
```

### `Components`
**PhoneComponent.kt**
```kotlin
@ActivityScope
@Subcomponent(modules = [PhoneModule::class])
interface PhoneComponent {
    fun inject(activity: DaggerSubComponentsBuilderActivity)


    @Subcomponent.Builder
    interface Builder{
        fun build() : PhoneComponent

    }
}
```

**UserBuilderComponent.kt**
```kotlin
@Singleton
@Component(modules = [UserModule::class])
interface UserBuilderComponent {
    fun getPhoneComponentBuilder() : PhoneComponent.Builder
}
```

### `Application`
**DiApplication.kt**
```kotlin
@HiltAndroidApp
class DiApplication : Application() {

    private lateinit var userBuilderComponent : UserBuilderComponent

    override fun onCreate() {
        super.onCreate()
        userBuilderComponent = DaggerUserBuilderComponent.builder().build()
    }

    fun provideDaggerUserBuilderComponent(): UserBuilderComponent { return userBuilderComponent }

}
```

### `Activity`
**MyActivity.kt**
```kotlin
class MyActivity : AppCompatActivity() {

    private lateinit var binding: ActivityDaggerSubComponentsBuilderBinding

    @Inject lateinit var phone : Phone

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityDaggerSubComponentsBuilderBinding.inflate(layoutInflater)
        setContentView(binding.root)
        setOnClickListeners();
    }

    private fun setOnClickListeners() {
        binding.apply {
            initiateId.setOnClickListener {

                val userBuilderComponent = (application as DiApplication).provideDaggerUserBuilderComponent()
                val phoneBuilderComp = userBuilderComponent.getPhoneComponentBuilder().build()
                phoneBuilderComp.inject(this@DaggerSubComponentsBuilderActivity)

                phone.startPhone()

            }
        }
    }
}
```