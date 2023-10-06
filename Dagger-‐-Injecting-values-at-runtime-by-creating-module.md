<div align="center">

| `Contents` |
| ---------- |
| [Observations](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Injecting-values-at-runtime-by-creating-module#observations) |
| [Output](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Injecting-values-at-runtime-by-creating-module#output) |
| [Code](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Injecting-values-at-runtime-by-creating-module#code) |

</div>


## `Observations`
* In projects sometimes we might need to pass the values dynamically, This means when we are creating the components(activity .. etc.) and not when dagger generates the code.
* So appropriate variable as placeholders has to be set during the generation stage itself so that we can pass values for those variables.
* In the output you can see that we had passed the dynamic value 20 from `activity` when the activity is being constructed.

## `Output`
```
WatchBattery constructor is invoked !
Watch class constructor is invoked !
buildWatch method in watch class is invoked with capacity 20
```

## `Code`

<div align="center">

| `Contents` |
| ---------- |
| [implementations](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Injecting-values-at-runtime-by-creating-module#implementations) |
| [Modules](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Injecting-values-at-runtime-by-creating-module#modules) |
| [Components](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Injecting-values-at-runtime-by-creating-module#components) |
| [Activity](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Injecting-values-at-runtime-by-creating-module#activity) |

</div>

## `implementations`
**WatchBattery.kt**
```kotlin
class WatchBattery @Inject constructor(
    private var batteryCapacity: Int
){

    init {
        printLog("WatchBattery constructor is invoked !")
    }

    fun startBatteryConfig(){
        printLog("WatchBattery started with configuration -> $batteryCapacity")
    }

    fun getCapacity(): Int {
        return batteryCapacity
    }

}
```
**Watch.kt**
```kotlin
class Watch @Inject constructor(
    private val watchBattery : WatchBattery
){

    init {
        printLog("Watch class constructor is invoked !")
    }

    fun buildWatch() {
        val capacity = watchBattery.getCapacity()
        printLog(
            "buildWatch method in watch class is invoked " +
            "with capacity $capacity"
        )
    }
}
```

## `Modules`
**WatchModule.kt**
```kotlin
@Module
@DisableInstallInCheck
class WatchModule(private var batteryCapacity: Int) {

    @Provides
    fun provideBattery() : WatchBattery {
        return WatchBattery(batteryCapacity)
    }

    @Provides
    fun provideWatch(watchBattery: WatchBattery) : Watch {
        return Watch(watchBattery)
    }

}
```

## `Components`
**WatchComponent.kt**
```kotlin
@Component(modules = [WatchModule::class])
interface WatchComponent {
    fun getWatch(): Watch
}
```

## `Activity`
**MyActivity.kt**
```kotlin
class DaggerConceptsActivity : AppCompatActivity() {

    private lateinit var binding: ActivityDaggerConceptsBinding

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityDaggerConceptsBinding.inflate(layoutInflater)
        setContentView(binding.root)
        setOnClickListener()
    }

    private fun setOnClickListener() {
        binding.apply {
            // Injecting values at runtime - Using module
            injectValAtRuntimeId.setOnClickListener {
                val comp = DaggerWatchComponent.builder().watchModule(WatchModule(20)).build()
                comp.getWatch().buildWatch()
            }
        }
    }
}
```