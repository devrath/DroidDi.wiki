<div align="center">

| **`Contents`** |
| -------------- |
| [`Hilt Basics`](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-About-Hilt#hilt-basics) |
| [`Hilt currently supports the following Android classes`](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-About-Hilt#hilt-currently-supports-the-following-android-classes) |
| [`Component lifetimes and scopes`](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-About-Hilt#component-lifetimes-and-scopes) |
| [`Component Hierarchy`](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-About-Hilt#component-hierarchy) |

</div>

-------

## `Hilt Basics`
<div align="center">

| **`Contents`** |
| -------------- |
| [`Application Class`](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-About-Hilt#application-class) |
| [`AndroidEntryPoint`](https://github.com/devrath/DroidDi/wiki/Hilt-%E2%80%90-About-Hilt#androidentrypoint) |

</div>

### `Application Class`
* Application class is mandatory for hilt, Based on the application class the application-wide singleton is created.
* We use the annotation `@HiltAndroidApp` annotated to the application class.
### `AndroidEntryPoint` 
* The `@AndroidEntryPoint` indicates that the dependencies will be provided by Hilt to your component.
* There can be more than one entry point.
* For each entry point hilt tries to generate individual `components`. By doing so it tries to get rid of the `dagger` `component` that was needed earlier. As a result, developers don't have to write them making it easier for the developers.
* If we annotate the `fragment`, we need to annotate the host `activity` as well.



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





