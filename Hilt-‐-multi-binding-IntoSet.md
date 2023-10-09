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


### `Modules`



### `Activity`
**MyActivity.kt**
```kotlin
@AndroidEntryPoint
class MyActivity : AppCompatActivity() {

    private lateinit var binding: ActivityHiltMultiBindingsSelectionBinding
 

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
