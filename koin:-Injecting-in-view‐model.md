
### `ViewModel`
```kotlin
class MainViewModel : ViewModel() {
   // ViewModel logic
}
```

### `Activity`
```kotlin
class MainActivity : ComponentActivity() {

    val viewModel: MainViewModel by viewModel()

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            KoinDemoTheme {
                Surface(
                    modifier = Modifier.fillMaxSize(),
                    color = MaterialTheme.colorScheme.background
                ) {
                    
                }
            }
        }
    }

}
```

### `DeclareViewModelModule`
```kotlin
val viewModelModules = module {
    viewModelOf(::MainViewModel)
}
```

### `ApplicationClass`
```kotlin
class KotlinApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        startKoin {
            androidContext(this@KotlinApplication)
            modules(viewModelModules)
        }
    }
}
```
