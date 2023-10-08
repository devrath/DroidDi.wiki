<div align="center">

| `Contents` |
| ---------- |
| [Observations](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-Field-Injection#observation) |
| [Output](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-Field-Injection#output) |
| [Code](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-Field-Injection#code) |

</div>

## `Observation`



## `Output`
```
// ----------> Class is loaded for the first time 
Macintosh constructor is invoked !
Microsoft constructor is invoked !
Computer constructor is invoked !
// ----------> Clicking the button to access the instance to perform a action the first time
Computer instance -> 122403514
Computer has started
// ----------> DEvice is rotated
Macintosh constructor is invoked !
Microsoft constructor is invoked !
Computer constructor is invoked !
// ----------> Clicking the button to access the instance to perform an action the second time
Computer instance -> 46739089
Computer has started
// ----------> Clicking the button to access the instance to perform an action a third time but now without rotation
Computer instance -> 46739089
Computer has started
```

## `Code`

<div align="center">

| `Contents` |
| ---------- |
| [Implementation](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-Field-Injection#implementation) |
| [Activity](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-Field-Injection#activity) |

</div>

## `Implementation`
**Macintosh.kt**
```kotlin
class Macintosh @Inject constructor() {
    init { PrintUtils.printLog("Macintosh constructor is invoked !") }
}
```
**Microsoft.kt**
```kotlin
class Microsoft @Inject constructor() {
    init { printLog("Microsoft constructor is invoked !") }
}
```
**Computer.kt**
```kotlin
class Computer @Inject constructor( var mac: Macintosh, var windows: Microsoft ) {
    init { printLog("Computer constructor is invoked !") }
    fun start() { printLog("Computer has started") }
}
```

## `Activity`
**MyActivity.kt**
```kotlin
@AndroidEntryPoint
class HiltFieldInjectionActivity : AppCompatActivity() {

    private lateinit var binding: ActivityHiltFieldInjectionBinding

    @Inject lateinit var computer: Computer

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityHiltFieldInjectionBinding.inflate(layoutInflater)
        setContentView(binding.root)
        setOnClickListeners();
    }

    private fun setOnClickListeners() {
        binding.apply {
            initiateId.setOnClickListener {
                PrintUtils.printLog("Computer instance -> "+computer.hashCode().toString())
                computer.start()
            }
        }
    }
}
```