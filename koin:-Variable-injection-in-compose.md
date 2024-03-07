## `Composable`
```kotlin
@Composable
fun VariableInjectionComposable(navController: NavHostController) {

    val myService = koinInject<HelloService>()

    Column(
        modifier = Modifier.fillMaxSize(),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center
    ) {

        val cxt = LocalContext.current

        AppButton(text = "Variable injection Demo", onClick = {
            Toast.makeText(cxt,myService.doSomething(),Toast.LENGTH_LONG).show()
        })


    }

}
```

## `Service Class`
```kotlin
interface HelloService {
    fun doSomething(): String
}
```

## `Service Class Implementation`
```kotlin
class HelloServiceImpl : HelloService {

    override fun doSomething(): String {
        return "Hello Service, Koin!"
    }

}
```

## `Define the module`
```kotlin
val singletonService = module {
    singleOf<HelloService>(::HelloServiceImpl)
}
```

## `Application`
```kotlin
class KotlinApplication : Application() {
    override fun onCreate() {
        super.onCreate()

        startKoin {
            androidContext(this@KotlinApplication)            
            modules(singletonService)
        }
    }
}
```