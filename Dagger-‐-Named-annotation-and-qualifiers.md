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
| [implementations](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Named-annotation-and-qualifiers#implementations) |
| [Modules](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Named-annotation-and-qualifiers#modules) |
| [Components](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Named-annotation-and-qualifiers#components) |
| [Activity](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Named-annotation-and-qualifiers#activity) |

</div>

### `implementations`

### `Modules`

### `Components`

### `Activity`