<div align="center">

| `Contents` |
| ---------- |
| [Observations](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-multi-binding-IntoMap#observation) |
| [Output](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-multi-binding-IntoMap#output) |
| [Code](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-multi-binding-IntoMap#code) |

</div>

## `Observation`


## `Output`
```
<------------------------------------>
KEY:->class com.istudio.di.modules.hilt.demos.multibinding_demo.into_map_demo.implementations.HassanCity
VALUE:->com.istudio.di.modules.hilt.demos.multibinding_demo.into_map_demo.implementations.HassanCity@3cd3875
56848944
<------------------------------------>
<------------------------------------>
KEY:->class com.istudio.di.modules.hilt.demos.multibinding_demo.into_map_demo.implementations.BangaloreCity
VALUE:->com.istudio.di.modules.hilt.demos.multibinding_demo.into_map_demo.implementations.BangaloreCity@512e00a
237385104
<------------------------------------>
```

## `Code`

<div align="center">

| `Contents` |
| ---------- |
| [Implementation](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-multi-binding-IntoMap#implementation) |
| [Modules](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-multi-binding-IntoMap#modules) |
| [Activity](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-multi-binding-IntoMap#activity) |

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
