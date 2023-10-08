<div align="center">

| `Contents` |
| ---------- |
| [Observations](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-multi-binding-ElementsIntoSet#observations) |
| [Output](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-multi-binding-ElementsIntoSet#output) |
| [Code](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-multi-binding-ElementsIntoSet#code) |

</div>

## `Observations`
* The observations and behaviors are same as mentioned [**_here in this link_**](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-multi-binding-IntoSet)
* The only difference being the `@Provides` method on how the objects are packed in the set


## `Output`
```
[com.istudio.di.modules.dagger.demos.multibindings.elementsintoset.implementation.Hyundai@1cf53ac, com.istudio.di.modules.dagger.demos.multibindings.elementsintoset.implementation.Maruti@3cd3875]
Hyundai ^-^ Output
Maruti ^-^ Output
```

## `Code`

<div align="center">

| `Contents` |
| ---------- |
| [Implementations](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-multi-binding-ElementsIntoSet#implementations) |
| [Modules](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-multi-binding-ElementsIntoSet#modules) |
| [Components](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-multi-binding-ElementsIntoSet#components) |
| [Activity](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-multi-binding-ElementsIntoSet#activity) |

</div>

### `Implementations`
**Car.kt**
```kotlin
interface Car {
    fun name() : String
}
```
**Hyundai.kt**
```kotlin
class Hyundai @Inject constructor() : Car {
    override fun name(): String {
        return "Hyundai ^-^ Output"
    }
}
```
**Maruti.kt**
```kotlin
class Maruti @Inject constructor() : Car {
    override fun name(): String {
        return "Maruti ^-^ Output"
    }
}
```

### `Modules`
**CarModule.kt**
```kotlin
@Module
@DisableInstallInCheck
interface CarModule {
    companion object {
        @Provides
        @ElementsIntoSet
        fun provideCars(): Set<@JvmSuppressWildcards Car> {
            return setOf(
                Hyundai(),
                Maruti()
            )
        }
    }
}
```

### `Components`
**CarComponent.kt**
```kotlin
@Component(modules = [CarModule::class])
interface CarComponent {
    fun inject(activity: DaggerMultiBindingElementsIntoSetActivity)
    fun provideCars(): Set<@JvmSuppressWildcards Car>
}
```

### `Activity`
**MyActivity.kt**
```kotlin
class MyActivity : AppCompatActivity() {

    private lateinit var binding: ActivityDaggerMultiBindingElementsIntoSetBinding

    @Inject lateinit var car : Set<@JvmSuppressWildcards Car>

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityDaggerMultiBindingElementsIntoSetBinding.inflate(layoutInflater)
        setContentView(binding.root)
        setOnClickListeners()
    }

    private fun setOnClickListeners() {
        binding.apply {
            initiateId.setOnClickListener {

                val component = DaggerCarComponent.builder().build()
                component.inject(this@DaggerMultiBindingElementsIntoSetActivity)
                // Print the entire set
                PrintUtils.printLog(car.toString())
                car.forEach { c ->
                    if(c is Maruti){
                        // Access Maruti specific functionalities
                        PrintUtils.printLog(c.name())
                    }else if(c is Hyundai){
                        // Access hyundai specific functionalities
                        PrintUtils.printLog(c.name())
                    }
                }
            }
        }
    }
}
```

