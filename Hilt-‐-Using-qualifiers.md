<div align="center">

| `Contents` |
| ---------- |
| [Observations](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-Using-qualifiers#observation) |
| [Output](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-Using-qualifiers#output) |
| [Code](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-Using-qualifiers#code) |

</div>

## `Observation`
* Here using the qualifier we can differentiate between two identical type instances belonging to different objects
* In the `Activity` you can see that the `cat` is injected and `annotated` with a `qualifier` belonging to `American cat`.
* This hilt will pick the American Instance belonging to the `Cat` interface.

## `Output`
```
Cat instance -> 166290303
American Cat Running
```

## `Code`

<div align="center">

| `Contents` |
| ---------- |
| [Qualifiers](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-Using-qualifiers#qualifiers) |
| [Implementation](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-Using-qualifiers#implementation) |
| [Modules](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-Using-qualifiers#modules) |
| [Activity](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-Using-qualifiers#activity) |

</div>

### `Qualifiers`
**AmericanCat.kt**
```kotlin
@Qualifier
annotation class AmericanCat()
```
**PersianCat.kt**
```kotlin
@Qualifier
annotation class PersianCat()
```

### `Implementation`
**Cat.kt**
```kotlin
interface Cat {
    fun getName() : String
}
```
**AmericanCatImpl.kt**
```kotlin
class AmericanCatImpl @Inject constructor(): Cat {
    override fun getName(): String {
        return "American Cat Running"
    }
}
```
**PersianCatImpl.kt**
```kotlin
class PersianCatImpl @Inject constructor() : Cat {
    override fun getName(): String {
        return "Persian Cat Running"
    }
}
```


### `Modules`
**CatModule.kt**
```kotlin
@InstallIn(ActivityComponent::class)
@Module
abstract class CatModule {
    @Binds
    @AmericanCat
    abstract fun provideAmericanCat(impl: AmericanCatImpl) : Cat

    @Binds
    @PersianCat
    abstract fun providePersianCat(impl : PersianCatImpl) : Cat
}
```


### `Activity`
**MyActivity.kt**
```kotlin
@AndroidEntryPoint
class HiltQualifiersActivity : AppCompatActivity() {

    private lateinit var binding: ActivityHiltQualifiersBinding

    @AmericanCat
    @Inject lateinit var cat : Cat

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityHiltQualifiersBinding.inflate(layoutInflater)
        setContentView(binding.root)
        setOnClickListeners();
    }

    private fun setOnClickListeners() {
        binding.apply {
            initiateId.setOnClickListener {
                PrintUtils.printLog("Cat instance -> "+cat.hashCode().toString())
                PrintUtils.printLog(cat.getName())
            }
        }
    }
}
```