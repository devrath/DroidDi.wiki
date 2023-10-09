<div align="center">

| `Contents` |
| ---------- |
| [Observations]() |
| [Output]() |
| [Code]() |

</div>

## `Observation`


## `Output`
```

```

## `Code`

<div align="center">

| `Contents` |
| ---------- |
| [Implementation]() |
| [Modules]() |
| [Activity]() |

</div>


### `Implementation`
**City.kt**
```kotlin
interface City {
    fun printInstance(name:String)
}
```
**HassanCity.kt**
```kotlin
class HassanCity @Inject constructor() : City {
    override fun printInstance(name: String) { }
}
```
**BangaloreCity.kt**
```kotlin
class BangaloreCity @Inject constructor() : City {
    override fun printInstance(name: String) { }
}
```


### `Modules`
**HiltCityModule.kt**
```kotlin
@InstallIn(SingletonComponent::class)
@Module
abstract class HiltCityModule {

    @Multibinds
    abstract fun multiBindsCityProviders(): Map<Class<*>, City>

    @Binds
    @IntoMap
    @ClassKey(HassanCity::class)
    abstract fun provideHassanCity(impl: HassanCity) : City

    @Binds
    @IntoMap
    @ClassKey(BangaloreCity::class)
    abstract fun provideBangaloreCity(impl: BangaloreCity) : City

}
```

### `Activity`
**MyActivity.kt**
```kotlin
@AndroidEntryPoint
class MyActivity : AppCompatActivity() {

    private lateinit var binding: ActivityHiltMultiBindingsSelectionBinding
    @Inject lateinit var cities : Map<Class<*>,@JvmSuppressWildcards City>

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityHiltMultiBindingsSelectionBinding.inflate(layoutInflater)
        setContentView(binding.root)
        setOnClickListeners();
    }

    private fun setOnClickListeners() {
        binding.apply {
            intoMapId.setOnClickListener {
                cities.forEach { city ->
                    PrintUtils.printLog("<------------------------------------>")
                    PrintUtils.printLog("KEY:->"+city.key)
                    PrintUtils.printLog("VALUE:->"+city.value)
                    PrintUtils.printLog(city.hashCode().toString())
                    PrintUtils.printLog("<------------------------------------>")
                }
            }
        }
    }
}
```
