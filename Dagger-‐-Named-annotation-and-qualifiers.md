<div align="center">

| `Contents` |
| ---------- |
| [Observations](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Named-annotation-and-qualifiers#observations) |
| [Output](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Named-annotation-and-qualifiers#output) |
| [Code](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Named-annotation-and-qualifiers#code) |

</div>

### `Observations`
* The `named annotations` or `qualifiers` are used to differentiate between two different values in a single class type that is being injected using the dagger.
* One such scenario is say you have an interface and 2 different implementations of the interface, Now you create 2 modules for this interface and then add both the modules in the component you are preparing. This would result in an error since `dagger` doesn't understand which implementation to use.
* We can resolve this by specifying a qualifier for this purpose.

### `Output`
```
OS type is Android
```

### `Code`

<div align="center">

| `Contents` |
| ---------- |
| [Implementations](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Named-annotation-and-qualifiers#implementations) |
| [Qualifiers]() |
| [Modules](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Named-annotation-and-qualifiers#modules) |
| [Components](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Named-annotation-and-qualifiers#components) |
| [Activity](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Named-annotation-and-qualifiers#activity) |

</div>

### `Implementations`
**OS.kt**
```kotlin
interface OS {
    fun getOsType()
}
```
**AndroidOs.kt**
```kotlin
class AndroidOs @Inject constructor() : OS {
    override fun getOsType() {
        printLog("OS type is Android")
    }
}
```
**AppleOs.kt**
```kotlin
class AppleOs @Inject constructor() : OS {
    override fun getOsType() {
        PrintUtils.printLog("OS type is IOS")
    }
}
```
### `Qualifiers`


### `Modules`

### `Components`

### `Activity`