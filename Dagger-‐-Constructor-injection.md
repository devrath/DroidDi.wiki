## `Observations`
* You can clearly see there are three implementations. 



## `Code`

### `implementations`

**Engine.kt**
```kotlin
class Engine @Inject constructor() {

    init {
        printLog("Engine constructor is invoked !")
    }

}
```

**Wheels.kt**
```kotlin
class Wheels @Inject constructor() {

    init {
        PrintUtils.printLog("Wheels constructor is invoked !")
    }

}
```

**Car.kt**
```kotlin
class Car @Inject constructor(
    var wheels: Wheels,
    var engine: Engine
) {

    init {
        printLog("Car constructor is invoked !")
    }

    fun start() {
        printLog("Car is Driving")
    }

}
```

### `Components`
**CarComponent**
```kotlin
@Component
interface CarComponent {
    fun getCar() : Car
}
```


### `implementations`
**MyActivity.kt**

```kotlin
class MyActivity : AppCompatActivity() {

    private lateinit var binding: ActivityDaggerConceptsBinding

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityDaggerConceptsBinding.inflate(layoutInflater)
        setContentView(binding.root)
        setOnClickListener()
    }

    private fun setOnClickListener() {
        binding.apply {
            // Constructor Injection
            constructorInjectionId.setOnClickListener {
                val car: Car = DaggerCarComponent.create().getCar()
                car.start()
            }
        }
    }
    
}
```




