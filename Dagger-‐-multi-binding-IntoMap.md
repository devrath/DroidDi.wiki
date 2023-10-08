<div align="center">

| `Contents` |
| ---------- |
| [Observations]() |
| [Output]() |
| [Code]() |

</div>

## `Observations`

## `Output`
```
class com.istudio.di.modules.dagger.demos.multibindings.intomap.implementation.Inkpen = com.istudio.di.modules.dagger.demos.multibindings.intomap.implementation.Inkpen@512e00a
class com.istudio.di.modules.dagger.demos.multibindings.intomap.implementation.Ballpen = com.istudio.di.modules.dagger.demos.multibindings.intomap.implementation.Ballpen@b08a07b
```

## `Code`

<div align="center">

| `Contents` |
| ---------- |
| [Implementations]() |
| [Modules]() |
| [Components]() |
| [Activity]() |

</div>

### `Implementations`

### `Modules`

### `Components`


### `Activity`
**MyActivity.kt**
```kotlin
class DaggerElementsIIntoMapActivity : AppCompatActivity() {

    private lateinit var binding: ActivityDaggerElementsIntoMapBinding

    @Inject
    lateinit var pen: Map<Class<*>,@JvmSuppressWildcards Pen>


    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityDaggerElementsIntoMapBinding.inflate(layoutInflater)
        setContentView(binding.root)
        setOnClickListeners();
    }

    private fun setOnClickListeners() {
        binding.apply {
            initiateId.setOnClickListener {
                // Inject the component into the activity

                val comp = DaggerPenComponent.builder()
                            .build().inject(this@DaggerElementsIIntoMapActivity)

                for ((key, value) in pen) {
                    // Access specific functionalities
                    PrintUtils.printLog("$key = $value")
                }
            }
        }
    }
}
```
