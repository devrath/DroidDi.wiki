<div align="center">

| `Contents` |
| ---------- |
| [Observations](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-multi-binding-ElementsIntoSet#observation) |
| [Output](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-multi-binding-ElementsIntoSet#output) |
| [Code](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-multi-binding-ElementsIntoSet#code) |

</div>

## `Observation`


## `Output`
```
<------------------------------------>
PLANET INSTANCE:->125173523
PLANET:-> com.istudio.di.modules.hilt.demos.multibinding_demo.elements_into_set_demo.implementations.Earth@775ff13
<------------------------------------>
<------------------------------------>
PLANET INSTANCE:->212309328
PLANET:-> com.istudio.di.modules.hilt.demos.multibinding_demo.elements_into_set_demo.implementations.Mars@ca79550
<------------------------------------>
```

## `Code`

<div align="center">

| `Contents` |
| ---------- |
| [Implementation](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-multi-binding-ElementsIntoSet#implementation) |
| [Modules](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-multi-binding-ElementsIntoSet#modules) |
| [Activity](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-multi-binding-ElementsIntoSet#activity) |

</div>


### `Implementation`
**Planet.kt**
```kotlin
interface Planet {
    fun printInstance(name:String)
}
```
**Earth.kt**
```kotlin
class Earth @Inject constructor() : Planet {
    override fun printInstance(name: String) {

    }
}
```
**Mars.kt**
```kotlin
class Mars @Inject constructor() : Planet {
    override fun printInstance(name: String) {

    }
}
```

### `Modules`

**HiltPlanetModule.kt**
```kotlin
@InstallIn(SingletonComponent::class)
@Module
object HiltPlanetModule {
    @Provides
    @ElementsIntoSet
    fun providePlanets(): Set<@JvmSuppressWildcards Planet> {
        return setOf(
            Earth(),
            Mars()
        )
    }
}
```


### `Activity`
**MyActivity.kt**
```kotlin
@AndroidEntryPoint
class MyActivity : AppCompatActivity() {

    private lateinit var binding: ActivityHiltMultiBindingsSelectionBinding
    // IntoSet
    @Inject lateinit var planets : Set<@JvmSuppressWildcards Planet>

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityHiltMultiBindingsSelectionBinding.inflate(layoutInflater)
        setContentView(binding.root)
        setOnClickListeners();
    }

    private fun setOnClickListeners() {
        binding.apply {
            usingIntoSetId.setOnClickListener {
                // IntoSet
                planets.forEach { planet ->
                    PrintUtils.printLog("<------------------------------------>")
                    PrintUtils.printLog("PLANET INSTANCE:->${planet.hashCode()}")
                    PrintUtils.printLog("PLANET:-> $planet")
                    PrintUtils.printLog("<------------------------------------>")
                }
            }
        }
    }
}
```
