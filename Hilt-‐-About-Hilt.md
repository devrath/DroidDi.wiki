## `Hilt currently supports the following Android classes`

<div align="center">

| `**Hilt Supports**` |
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

## `Hilt component for Android classes`

<div align="center">

| `**Hilt Component**` | `**Injected For**` |
| -------------------- | ------------------ |
| `SingletonComponent` | `Application` |
| `ViewModelComponent` | `ViewModel` |
| `ActivityComponent` | `Activity` |
| `FragmentComponent` | `Fragment` |
| `ViewComponent` | `View` |
| `ServiceComponent` | `Service` |

</div>

## `Component lifetimes and scopes`

<div align="center">

| `**Android class**` | `**Generated Component**` |  `**Scope**` | `**Created At**` | `**Destroyed At**` |
| --------------------| ------------------------- | ------------ | ---------------- | ------------------ |
| `Application` | `SingletonComponent` | `@Singleton` | `Application#onCreate()` | `Application destroyed` |
| `Activity` | `ActivityCompoment` | `@ActivityScoped` | `Activity#onCreate()` | `Activity#onDestroyed()` |
| `ViewModel` | `ViewModelComponent` | `@ViewModelScoped` | `ViewModel created` | `ViewModel destroyed` |
| `Fragment` | `FragmentComponent` | `@FragmentScoped` | `Fragment#onAttach()` | `Activity#onDestroy()` |
| `View` | `ViewCompoenet` | `@ViewScoped` | `View#super()` | `View destroyed` |
| `Service` | `ServiceComponent` | `@ServiceScoped` | `Service#onCreate()` | `Service#onDestroy()` |

</div>
