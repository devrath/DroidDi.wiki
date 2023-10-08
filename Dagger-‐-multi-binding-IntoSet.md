<div align="center">

| `Contents` |
| ---------- |
| [Observations](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-multi-binding-IntoSet#observations) |
| [Output](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-multi-binding-IntoSet#output) |
| [Code](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-multi-binding-IntoSet#code) |

</div>

## `Observations`

## `Output`

## `Code`

<div align="center">

| `Contents` |
| ---------- |
| [Scopes](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-multi-binding-IntoSet#scopes) |
| [Implementations](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-multi-binding-IntoSet#implementations) |
| [Modules](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-multi-binding-IntoSet#modules) |
| [Components](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-multi-binding-IntoSet#components) |
| [Application](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-multi-binding-IntoSet#application) |
| [Activity](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-multi-binding-IntoSet#activity) |

</div>

### `Scopes`

### `Implementations`

### `Modules`

### `Components`

### `Application`

### `Activity`
**MyActivity.kt**
```kotlin
class DaggerMultiBindingIntoSetActivity : AppCompatActivity() {

    private lateinit var binding: ActivityDaggerMultiBindingIntoSetBinding

    @Inject lateinit var telivision: Set<@JvmSuppressWildcards Telivision>

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityDaggerMultiBindingIntoSetBinding.inflate(layoutInflater)
        setContentView(binding.root)
        setOnClickListeners();
    }

    private fun setOnClickListeners() {
        binding.apply {
            initiateId.setOnClickListener {
                // Inject the component into the activity
                val comp = DaggerTelivisionComponent.builder().build()
                comp.inject(this@DaggerMultiBindingIntoSetActivity)
                // Print the entire set
                println(telivision)
                // Iterate the set of objects
                telivision.forEach { tv ->
                    if(tv is Samsung){
                        // Access Samsung specific functionalities
                        println(tv.name())
                    }else if(tv is Lg){
                        // Access Lg specific functionalities
                        println(tv.name())
                    }
                }
            }
        }
    }

}
```