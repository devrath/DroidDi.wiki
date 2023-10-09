<div align="center">

| `Contents` |
| ---------- |
| [Observations](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-Interface-Injection#observation) |
| [Output](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-Interface-Injection#output) |
| [Code](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-Interface-Injection#code) |

</div>

## `Observation`
* If you observe the `Religion` class type has the object of `Buddhism` Religion instantiated by the hilt.
* Now when you inject the `Religion` into the activity, You get the `Buddhism` reference.

## `Output`
```
Religion instance -> 226246109
BuddhismReligion -> Printed
```

## `Code`

<div align="center">

| `Contents` |
| ---------- |
| [Implementation](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-Interface-Injection#implementation) |
| [Modules](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-Interface-Injection#modules) |
| [Activity](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-Interface-Injection#activity) |

</div>

### `Implementation`
**Religion.kt**
```kotlin
interface Religion {
    fun getReligionName() : String
}
```
**JainismReligion.kt**
```kotlin
class JainismReligion @Inject constructor() : Religion {
    override fun getReligionName(): String {
        return "JainismReligion -> Printed"
    }
}
```
**Hinduism.kt**
```kotlin
class Hinduism {
    init {
        PrintUtils.printLog("Hinduism constructor is invoked !")
    }
}
```
**BuddhismReligion.kt**
```kotlin
class BuddhismReligion @Inject constructor() : Religion {
    override fun getReligionName(): String {
        return "BuddhismReligion -> Printed"
    }
}
```

### `Modules`
**ReligionModule.kt**
```kotlin
@InstallIn(ActivityComponent::class)
@Module
object ReligionModule {
    @Provides
    fun providesHinduism() : Hinduism { return Hinduism() }
    @Provides
    fun providesReligion() : Religion { return BuddhismReligion() }
}
```

### `Activity`
**MyActivity.kt**
```kotlin
@AndroidEntryPoint
class MyActivity : AppCompatActivity() {

    private lateinit var binding: ActivityHiltInterfaceInjectionBinding

    @Inject lateinit var religion : Religion

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityHiltInterfaceInjectionBinding.inflate(layoutInflater)
        setContentView(binding.root)
        setOnClickListeners();
    }

    private fun setOnClickListeners() {
        binding.apply {
            initiateId.setOnClickListener {
                PrintUtils.printLog("Religion instance -> "+religion.hashCode().toString())
                PrintUtils.printLog(religion.getReligionName())
            }
        }
    }
}
```