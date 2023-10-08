<div align="center">

| `Contents` |
| ---------- |
| [Observations](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Using-sub%E2%80%90components-with-the-factory-way#observations) |
| [Output](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Using-sub%E2%80%90components-with-the-factory-way#output) |
| [Code](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Using-sub%E2%80%90components-with-the-factory-way#code) |

</div>

## `Observations`
* Let's take the example below mentioned here where we mention the `userComponent` at the `application` level. It has the scope of the entire application
* In the `UserComponent` we mention the access to the subcomponent using the `Class.Factory` way and keep the reference.
* In the `child-component` we mention the component as `@Subcomponent` indicating it as the child component.
* In the activity we can access the parent component and using the factory reference kept, we shall access the child component.
* Also the factory way of implementing the child sub-component is better than the builder way since we do not need to mention the method in the factory as we do in the builder.

## `Output`
```
Phone is started for the user Superman
```

## `Code`

<div align="center">

| `Contents` |
| ---------- |
| [Scopes](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Using-sub%E2%80%90components-with-the-factory-way#scopes) |
| [Implementations](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Using-sub%E2%80%90components-with-the-factory-way#implementations) |
| [Modules](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Using-sub%E2%80%90components-with-the-factory-way#modules) |
| [Components](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Using-sub%E2%80%90components-with-the-factory-way#components) |
| [Application](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Using-sub%E2%80%90components-with-the-factory-way#diapplication) |
| [Activity](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Using-sub%E2%80%90components-with-the-factory-way#activity) |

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
    fun inject(activity: MyActivity)

    @Subcomponent.Factory
    interface Factory{
        fun create() : PhoneComponent
    }
}
```
**UserComponent.kt**
```
@Singleton
@Component(modules = [UserModule::class])
interface UserComponent {
    fun getPhoneComponentFactory() : PhoneComponent.Factory
}
```

### `DiApplication`
**DiApplication.kt**
```kotlin
@HiltAndroidApp
class DiApplication : Application() {

    private lateinit var userComponent : UserComponent

    override fun onCreate() {
        super.onCreate()
        userComponent = DaggerUserComponent.builder().build()
    }
    fun provideDaggerUserComponent(): UserComponent { return userComponent }
}
```


### `Activity`
```kotlin
class MyActivity : AppCompatActivity() {

    private lateinit var binding: ActivityDaggerSubComponentsFactoryBinding

    @Inject lateinit var phone : Phone

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityDaggerSubComponentsFactoryBinding.inflate(layoutInflater)
        setContentView(binding.root)
        setOnClickListeners();
    }

    private fun setOnClickListeners() {
        binding.apply {
            initiateId.setOnClickListener {
                val userComp = (application as DiApplication).provideDaggerUserComponent()
                val phoneComp = userComp.getPhoneComponentFactory().create()
                phoneComp.inject(this@DaggerSubComponentsFactoryActivity)

                phone.startPhone()
            }
        }
    }
}
```