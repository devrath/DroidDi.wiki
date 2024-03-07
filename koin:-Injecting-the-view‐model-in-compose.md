## `Composable`
```kotlin
@Composable
fun VariableInjectionComposable(navController: NavHostController) {

    val vm = koinViewModel<VariableInjectionVm>()

    Column(
        modifier = Modifier.fillMaxSize(),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center
    ) {

    }

}
```

## `Composable ViewModel`
```kotlin
class VariableInjectionVm() : ViewModel() {

}
```