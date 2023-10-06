<div align="center">

| `Contents` |
| ---------- |
| [Observations](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Injecting-third-party-classes#observations) |
| [Output](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Injecting-third-party-classes#output) |
| [Code](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Injecting-third-party-classes#code) |

</div>

## `Observations`
* Sometimes we come across scenarios where we need to inject third-party objects in the constructor or the field in a project
* We know that the third-party classes are not editable and we cannot modify them. So there is a way we can inject the third-party object using the dagger.
* We use `modules` that dagger provides where we can create the object and return for the `@provides` annotation.
* We need to make sure, we mention this module in `@Component` annotated array in the `component` class. 
* We can use both `constructor` and `field` injections for this purpose.


## `Output`
```
Samsung mobile constructor is invoked !
Running samsung mobile !
```

## `Code`

<div align="center">

| `Contents` |
| ---------- |
| [implementations](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Injecting-third-party-classes#implementations) |
| [Modules](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Injecting-third-party-classes#modules) |
| [Components](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Injecting-third-party-classes#components) |
| [Activity](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Injecting-third-party-classes#activity) |

</div>

## `implementations`
**SamsungRemote.kt**
```kotlin
class SamsungRemote {

    init { printLog("Samsung mobile constructor is invoked !") }

    fun runMobile() { printLog("Running samsung mobile !") }

}
```
## `Modules`
**SamsungRemoteModule.kt**
```kotlin
@Module
@DisableInstallInCheck
class SamsungRemoteModule {
    @Provides
    fun provideSamsungRemote(): SamsungRemote {
        return SamsungRemote()
    }
}
```

## `Components`
**RemoteComponent.kt**
```kotlin
@Component(modules = [SamsungRemoteModule::class])
interface RemoteComponent {

    fun getMobile() : SamsungRemote

}
```

## `Activity`
**MyActivity.kt**
```kotlin
class MyActivity : AppCompatActivity() {

    private lateinit var binding: ActivityDaggerConceptsBinding

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityDaggerConceptsBinding.inflate(layoutInflater)
        setContentView(binding.root)
        setOnClickListener()
    }

    private fun setOnClickListener() {
        binding.apply {
            // Injecting third party classes
            injectingThirdPartyId.setOnClickListener {
                val samsungMobileComponent = DaggerRemoteComponent.create().getMobile()
                samsungMobileComponent.runMobile()
            }
        }
    }
}
```