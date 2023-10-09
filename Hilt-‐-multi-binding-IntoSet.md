<div align="center">

| `Contents` |
| ---------- |
| [Observations](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-multi-binding-IntoSet#observation) |
| [Output](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-multi-binding-IntoSet#output) |
| [Code](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-multi-binding-IntoSet#code) |

</div>

## `Observation`


## `Output`
```
<------------------------------------>
211308169
COUNTRY INSTANCE:->211308169
COUNTRY:-> com.istudio.di.modules.hilt.demos.multibinding_demo.into_set_demo.implementations.America@c984e89
<------------------------------------>
<------------------------------------>
196959886
COUNTRY INSTANCE:->196959886
COUNTRY:-> com.istudio.di.modules.hilt.demos.multibinding_demo.into_set_demo.implementations.Russia@bbd5e8e
<------------------------------------>
```

## `Code`

<div align="center">

| `Contents` |
| ---------- |
| [Implementation](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-multi-binding-IntoSet#implementation) |
| [Modules](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-multi-binding-IntoSet#modules) |
| [Activity](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-multi-binding-IntoSet#activity) |

</div>


### `Implementation`
**Country.kt**
```kotlin
interface Country {
    fun printInstance(name:String)
}
```
**Russia.kt**
```kotlin
class Russia @Inject constructor() : Country {
    override fun printInstance(name: String) {

    }
}
```
**America.kt**
```kotlin
class America @Inject constructor() : Country {
    override fun printInstance(name: String) {

    }
}
```

### `Modules`
**HiltCountryModule.kt**
```kotlin
@InstallIn(SingletonComponent::class)
@Module
interface HiltCountryModule {

    @Binds
    @IntoSet
    fun bindAmerica(country : America) : Country

    @Binds
    @IntoSet
    fun bindRussia(country : Russia) : Country

}
```

### `Activity`
**MyActivity.kt**
```kotlin
@AndroidEntryPoint
class MyActivity : AppCompatActivity() {

    private lateinit var binding: ActivityHiltMultiBindingsSelectionBinding
 
    @Inject lateinit var countries : Set<@JvmSuppressWildcards Country>

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityHiltMultiBindingsSelectionBinding.inflate(layoutInflater)
        setContentView(binding.root)
        setOnClickListeners();
    }

    private fun setOnClickListeners() {
        binding.apply {
            usingIntoSetId.setOnClickListener {
                countries.forEach { country ->
                    PrintUtils.printLog("<------------------------------------>")
                    PrintUtils.printLog(country.hashCode().toString())
                    PrintUtils.printLog("COUNTRY INSTANCE:->${country.hashCode()}")
                    PrintUtils.printLog("COUNTRY:-> $country")
                    PrintUtils.printLog("<------------------------------------>")
                }
            }
        }
    }
}
```
