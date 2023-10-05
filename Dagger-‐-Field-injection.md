<div align="center">

| `Contents` |
| ---------- |
| [Observations](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Constructor-injection#observations) |
| [Output](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Constructor-injection#output) |
| [Code](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Constructor-injection#code) |

</div>


## `Observations`
* You can clearly see there are three implementations(`Wheels`, `Engine`, and `Car`).

```
// Dagger generates the component from it we can build the component 
val mobileComponent = DaggerMobileComponent.builder().build()
// Here we pass the context of the activity since we need the context for field injection for dagger
mobileComponent.inject(this@DaggerConceptsActivity)
// Access the methods of the class from the field injected variable
mobile.runMobile()
```

## `Output`
```java
Battery constructor is invoked !
Screen constructor is invoked !
Mobile constructor is invoked !
Mobile is running !
```

## `Code`
