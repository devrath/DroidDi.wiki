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

## `Modules`

## `Components`

## `Activity`


