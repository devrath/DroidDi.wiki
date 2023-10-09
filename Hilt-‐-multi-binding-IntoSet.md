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


### `Modules`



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
                
            }
        }
    }
}
```
