## `Hilt currently supports the following Android classes`

<div align="center">

| **`Hilt Supports`** |
| ------------- |
| `Application` |
| `Activity` |
| `Fragment` |
| `View-Model` |
| `View` |
| `Service` |
| `BroadcasrReciever` |
| `Compose` |
| `Navigation` |
| `WorkManager` |

</div>

## `Component lifetimes and scopes`

<div align="center">

| **`Android class`** | **`Generated Component`** |  **`Scope`** | **`Created At`** | **`Destroyed At`** | **`Injected For`** |
| --------------------| ------------------------- | ------------ | ---------------- | ------------------ | ------------------ |
| `Application` | `SingletonComponent` | `@Singleton` | `Application#onCreate()` | `Application destroyed` | `Application` |
| `Activity` | `ActivityCompoment` | `@ActivityScoped` | `Activity#onCreate()` | `Activity#onDestroyed()` | `Activity` |
| `ViewModel` | `ViewModelComponent` | `@ViewModelScoped` | `ViewModel created` | `ViewModel destroyed` | `ViewModel` |
| `Fragment` | `FragmentComponent` | `@FragmentScoped` | `Fragment#onAttach()` | `Fragment#onDestroy()` | `Fragment` |
| `View` | `ViewCompoenet` | `@ViewScoped` | `View#super()` | `View destroyed` | `View` |
| `Service` | `ServiceComponent` | `@ServiceScoped` | `Service#onCreate()` | `Service#onDestroy()` | `Service` |

</div>

## `Component Hierarchy`
![hilt-hierarchy](https://github.com/devrath/DroidDi/assets/1456191/583ef6a0-9a20-4500-a264-f56168cd93d2)





