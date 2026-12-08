# Jetpack Compose: Study Guide and 35 Scenario Questions

**How to use it:** read Part 1 and type the examples into Android Studio. Then read Part 3. Answer each scenario in Parts 2 and 4 aloud before reading the answer.

---

# Part 1: Learn Compose

## 1. The core idea
Compose is **declarative**: `UI = f(state)`. You describe the screen for the current state. When state changes, Compose calls the affected functions again. This is **recomposition**.

```kotlin
@Composable
fun Greeting(name: String) {
    Text("Hello, $name")
}
```

Composables can run often, in any order, or be skipped. Keep them fast and free of side effects.

## 2. The three phases
1. **Composition:** what to show.
2. **Layout:** measure and place.
3. **Drawing:** paint.

Reading state in a later phase means less work when it changes.

## 3. Layouts and modifiers
`Column` stacks vertically, `Row` horizontally and `Box` overlaps. **Modifier order matters.**

```kotlin
Modifier.padding(16.dp).background(Color.Red)   // padding is outside the red area
Modifier.background(Color.Red).padding(16.dp)   // padding is inside the red area
```

## 4. State

```kotlin
@Composable
fun Counter() {
    var count by rememberSaveable { mutableStateOf(0) }
    Button(onClick = { count++ }) { Text("Clicked $count") }
}
```

| API | Survives recomposition | Survives rotation | Survives system process death |
|---|---|---|---|
| `remember` | Yes | No | No |
| `rememberSaveable` | Yes | Yes | Yes (saveable types) |
| `ViewModel` | Yes | Yes | No |
| `SavedStateHandle` | Yes | Yes | Yes |

## 5. State hoisting
Move state up to the caller. **State goes down, events go up.**

```kotlin
@Composable
fun SearchBar(query: String, onQueryChange: (String) -> Unit) {
    TextField(value = query, onValueChange = onQueryChange)
}
```

This makes the component reusable, testable and driven by a single source of truth.

## 6. ViewModel and unidirectional data flow

```kotlin
data class UiState(
    val loading: Boolean = false,
    val items: List<String> = emptyList(),
    val error: String? = null
)

@HiltViewModel
class ItemsViewModel @Inject constructor(
    private val repo: ItemsRepository
) : ViewModel() {
    private val _state = MutableStateFlow(UiState())
    val state = _state.asStateFlow()

    fun load() = viewModelScope.launch {
        _state.update { it.copy(loading = true, error = null) }
        try {
            val items = repo.items()
            _state.update { it.copy(loading = false, items = items) }
        } catch (e: IOException) {
            _state.update { it.copy(loading = false, error = "Check your connection") }
        }
    }
}

@Composable
fun ItemsRoute(vm: ItemsViewModel = hiltViewModel()) {
    val state by vm.state.collectAsStateWithLifecycle()
    ItemsScreen(state, onRetry = { vm.load() })
}
```

## 7. Side effects

| API | Use it for |
|---|---|
| `LaunchedEffect(key)` | Suspend work tied to the composition; restarts when the key changes |
| `rememberCoroutineScope()` | Launching from a callback such as a click |
| `DisposableEffect(key)` | Register and unregister listeners |
| `SideEffect` | Publish Compose state to non-Compose code after each successful recomposition |
| `rememberUpdatedState` | Use the latest value without restarting an effect |
| `derivedStateOf` | State that changes less often than its inputs |
| `snapshotFlow` | Turn Compose state into a Flow |
| `produceState` | Turn a non-Compose source into State |

## 8. Lists

```kotlin
LazyColumn {
    items(items = products, key = { it.id }, contentType = { "product" }) { product ->
        ProductRow(product)
    }
}
```

`LazyColumn` composes roughly what is visible. Stable keys keep item state correct when the list changes.

## 9. Performance
- **Stability:** Compose can skip a composable when its inputs are unchanged. With strong skipping (default since Kotlin 2.0.20), unstable parameters are compared by instance and stable ones by `equals`.
- Use immutable models; mark with `@Immutable` or `@Stable` only when the promise is true.
- Defer state reads: `Modifier.offset { IntOffset(x(), 0) }`.
- Measure **release** builds with R8. Use Layout Inspector, compiler reports, Macrobenchmark and Baseline Profiles.

## 10. Theming, navigation, interop and testing
- **Theming:** `MaterialTheme` supplies colors, typography and shapes. `CompositionLocal` passes tree-wide values.
- **Navigation:** pass IDs, not large objects. Know Navigation Compose, and read about Navigation 3.
- **Interop:** `ComposeView` puts Compose in Views; `AndroidView` puts Views in Compose.
- **Testing:**

```kotlin
@get:Rule val rule = createComposeRule()

@Test
fun showsRetryOnError() {
    var retried = false
    rule.setContent {
        ItemsScreen(UiState(error = "Offline"), onRetry = { retried = true })
    }
    rule.onNodeWithText("Retry").performClick()
    assertTrue(retried)
}
```

---

# Part 2: 20 Scenario-Based Questions

### 1. A counter resets to zero on rotation. Why?
`remember` is lost when the Activity is recreated. Use `rememberSaveable` for UI state, or a ViewModel for screen state.

### 2. You add to a `mutableListOf()` held in state, but the UI does not update.
Compose cannot observe changes inside a plain mutable list. Use `mutableStateListOf()`, or assign a new immutable list: `items = items + newItem`.

### 3. An API is called again and again while a screen is shown.
The call is in the composable body, so it runs on each recomposition. Load from the ViewModel, or use `LaunchedEffect(id)`. Note that `LaunchedEffect` runs again if the screen re-enters composition, so cache in the ViewModel.

### 4. A snackbar should appear when a button is clicked.
Use `rememberCoroutineScope()` and call `scope.launch { snackbarHostState.showSnackbar("Saved") }` in `onClick`.

### 5. A splash screen calls `onTimeout` after 3 seconds, but it calls an outdated lambda.
```kotlin
val current by rememberUpdatedState(onTimeout)
LaunchedEffect(Unit) { delay(3000); current() }
```
The timer is not restarted, and the latest lambda is used.

### 6. A "scroll to top" button causes recomposition on every scroll pixel.
```kotlin
val show by remember { derivedStateOf { listState.firstVisibleItemIndex > 0 } }
```
Readers recompose only when the Boolean changes.

### 7. After deleting a row, the checkbox state moves to another row.
Items are identified by position. Add `key = { it.id }`. Keep important checked state in the screen state.

### 8. A large list scrolls poorly.
Test a release build first. Then check: lazy list used, keys and `contentType` set, no sorting or formatting during composition, images sized correctly, stable models. Add a Baseline Profile and measure with Macrobenchmark.

### 9. A child recomposes although its data looks unchanged.
Check whether a new instance is passed each time (for example `list.filter {}` in the parent), whether the type is unstable, and where state is read. `remember(list) { list.filter { it.active } }` or move the filtering to the ViewModel.

### 10. An animated offset makes the whole screen janky.
State is read during composition. Use the lambda form `Modifier.offset { }` or `graphicsLayer { }` so the read happens in layout or draw.

### 11. You need to register a lifecycle observer and avoid leaks.
```kotlin
val owner = LocalLifecycleOwner.current
DisposableEffect(owner) {
    val observer = LifecycleEventObserver { _, event -> /* handle */ }
    owner.lifecycle.addObserver(observer)
    onDispose { owner.lifecycle.removeObserver(observer) }
}
```

### 12. A Flow keeps collecting while the app is in the background.
Use `collectAsStateWithLifecycle()` in place of `collectAsState()`. For the upstream, use `stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), initial)`.

### 13. A navigation event fires again after rotation.
It is stored as state and never cleared. Model it as state and mark it consumed once handled. A `Channel` is an alternative, but delivery needs care when no collector is active.

### 14. Typing in a text field is laggy or the cursor jumps.
The value is likely making an asynchronous round trip. Update text state synchronously, or use the state-based `TextField` with `TextFieldState`. Debounce only the search: `snapshotFlow { state.text.toString() }.debounce(300)`.

### 15. You must show a legacy chart View inside Compose.
```kotlin
AndroidView(
    factory = { context -> ChartView(context) },
    update = { view -> view.setData(data) }
)
```
Create in `factory`, apply state in `update`. In lazy lists, consider `onReset` for reuse.

### 16. You are migrating a large XML app to Compose.
Migrate step by step: build the theme and shared components first, write new screens in Compose, then convert existing screens through `ComposeView`. Set a suitable `ViewCompositionStrategy` in Fragments and keep ViewModels unchanged.

### 17. You are designing a reusable button for an SDK.
Hoist state, expose `modifier: Modifier = Modifier` as the first optional parameter, use slot APIs (`content: @Composable RowScope.() -> Unit`), provide defaults, support theming and accessibility, and keep the public API backward compatible.

### 18. TalkBack reads a product card as many separate pieces.
Use `Modifier.semantics(mergeDescendants = true) {}` (a `clickable` parent already merges). Add content descriptions to meaningful images, `null` for decorative ones, and keep touch targets at least 48dp.

### 19. A form with many fields recomposes widely on each keystroke.
Pass each field only the value it needs, not the whole state object. Keep reads low in the tree and use stable callbacks. Confirm with Layout Inspector before and after.

### 20. A banking screen shows sensitive data. How do you protect it?
Set `FLAG_SECURE` on the window with a `DisposableEffect` and remove it on dispose (coordinate if several screens use it). Mask values by default, do not put secrets in `rememberSaveable` or navigation arguments, and do not log UI state.

---

# Part 3: Advanced and Remaining Topics

## 11. Compose internals
- The **compiler plugin** adds a `Composer` to composables and tracks groups and changed parameters.
- The **slot table** stores remembered values and the composition structure. Identity comes from the call site; use `key()` to add your own.
- The **snapshot system** records which scopes read a state object and invalidates them when it changes. Use `Snapshot.withMutableSnapshot { }` to apply several writes together from a background thread.
- A **recomposition scope** is the smallest restartable block that can run again. `Column`, `Row` and `Box` are inline, so they do not create their own scope.

## 12. Custom layouts
Measure each child once, choose a size, then place.

```kotlin
@Composable
fun SimpleColumn(modifier: Modifier = Modifier, content: @Composable () -> Unit) {
    Layout(content, modifier) { measurables, constraints ->
        val items = measurables.map { it.measure(constraints.copy(minHeight = 0)) }
        val width = constraints.constrainWidth(items.maxOfOrNull { it.width } ?: 0)
        val height = constraints.constrainHeight(items.sumOf { it.height })
        layout(width, height) {
            var y = 0
            items.forEach { it.placeRelative(0, y); y += it.height }
        }
    }
}
```

- `SubcomposeLayout`: compose some content after measuring other content. It costs more.
- `BoxWithConstraints`: choose content based on available space.
- `ConstraintLayout`: useful for complex relative positioning, using `createRefs()` and `constrainAs()`.

## 13. Custom modifiers
Prefer chaining existing modifiers. For custom behaviour, use `Modifier.Node`, which is more efficient than `composed {}`.

```kotlin
private class DotNode(var color: Color) : Modifier.Node(), DrawModifierNode {
    override fun ContentDrawScope.draw() {
        drawContent()
        drawCircle(color, radius = 4.dp.toPx(), center = Offset(size.width, 0f))
    }
}

private data class DotElement(val color: Color) : ModifierNodeElement<DotNode>() {
    override fun create() = DotNode(color)
    override fun update(node: DotNode) { node.color = color }
}

fun Modifier.badgeDot(color: Color) = this then DotElement(color)
```

## 14. Canvas and drawing

```kotlin
Canvas(Modifier.size(100.dp)) {
    drawArc(Color.Blue, startAngle = -90f, sweepAngle = 270f,
        useCenter = false, style = Stroke(width = 8.dp.toPx()))
}
```

Use `drawBehind` for simple backgrounds and `drawWithCache` to reuse brushes and paths.

## 15. Animation

| Need | API |
|---|---|
| Animate one value | `animateDpAsState`, `animateColorAsState` |
| Show or hide | `AnimatedVisibility` |
| Swap content | `AnimatedContent`, `Crossfade` |
| Several values from one state | `updateTransition` |
| Repeat forever | `rememberInfiniteTransition` |
| Coroutine control, gestures | `Animatable` |
| Shared elements | `SharedTransitionLayout` |

## 16. Gestures
- Simple: `clickable`, `combinedClickable`, `draggable`, `scrollable`.
- Custom: `pointerInput(key) { detectTapGestures(onDoubleTap = { }) }`.
- Snapping drags: `anchoredDraggable`.
- Swipe actions: `SwipeToDismissBox`.
- Parent and child scrolling: `nestedScroll`.

## 17. Scaffold and Material 3

```kotlin
Scaffold(
    topBar = { TopAppBar(title = { Text("Accounts") }) },
    snackbarHost = { SnackbarHost(snackbarHostState) }
) { innerPadding ->
    AccountList(Modifier.padding(innerPadding))
}
```

Some Material 3 APIs, such as `TopAppBar` in several versions, need an experimental opt-in.

## 18. Adaptive layouts
Decide by **window size class**, not device type. Look at `NavigationSuiteScaffold` and `ListDetailPaneScaffold` for phones, tablets and foldables. Handle resizing without losing state.

## 19. Focus, keyboard and insets
- `FocusRequester` moves focus; request it from an effect, not during composition.
- `KeyboardOptions(imeAction = ImeAction.Next)` with `focusManager.moveFocus(FocusDirection.Down)`.
- Call `enableEdgeToEdge()` and handle insets with `safeDrawingPadding()`, `imePadding()` or Scaffold padding.

## 20. Navigation and deep links

```kotlin
@Serializable data class Product(val id: String)

composable<Product>(
    deepLinks = listOf(navDeepLink<Product>(basePath = "https://example.com/product"))
) { entry ->
    ProductScreen(entry.toRoute<Product>().id)
}
```

**App Links** also need an `autoVerify="true"` intent filter in the manifest and an `assetlinks.json` file on your domain. Treat link parameters as untrusted input.

## 21. Images, Paging and previews
- Images: `AsyncImage` from Coil, with a size, placeholder and error image.
- Paging: `val items = pager.flow.collectAsLazyPagingItems()`, with `items.itemKey { it.id }` and handling of `loadState`.
- Previews: `@Preview` with light, dark and large font variants. Preview the stateless composable.

## 22. Testing in depth
- Find by text or content description; use `testTag` when there is no better handle.
- Control animations with `rule.mainClock.autoAdvance = false` and `advanceTimeBy()`.
- Wait for conditions with `rule.waitUntil { }`, not `Thread.sleep`.
- Unit test ViewModels separately and add screenshot tests for visual changes.

---

# Part 4: More Scenario Questions

### 21. A tag list must wrap to the next line.
Use `FlowRow`. Write a custom `Layout` only if you need placement rules it cannot give.

### 22. Two buttons must be as wide as the wider one.
Give the parent `Column` `Modifier.width(IntrinsicSize.Max)` and each button `fillMaxWidth()`.

### 23. A list inside a vertically scrolling Column crashes.
The `LazyColumn` receives unbounded height. Use one `LazyColumn` with `item { }` for the header and `items()` for rows.

### 24. `pointerInput(Unit)` keeps calling an old callback.
The gesture block does not restart. Wrap the callback with `rememberUpdatedState`, or use a key that changes when the block must restart.

### 25. A card should expand smoothly.
Add `Modifier.animateContentSize()` and toggle the content with state.

### 26. The keyboard covers the login button.
Enable edge-to-edge, use `imePadding()` and make the form scrollable. Check that insets are not applied twice.

### 27. Content is hidden behind the top bar.
The `Scaffold` content ignored `innerPadding`. Apply it, or pass it as `contentPadding` to a lazy list.

### 28. A tablet should show list and detail side by side.
Switch on window size class or use `ListDetailPaneScaffold`. Keep the selected ID in saveable state so folding or resizing keeps the selection.

### 29. A deep link opens a payment screen while the user is signed out.
Check authentication first, keep the destination, send the user to login, then continue. Validate every parameter and never complete a payment from the link alone.

### 30. A custom modifier built with `composed {}` is slow in a long list.
Rewrite it with `Modifier.Node` and `ModifierNodeElement`, which can be updated without composing again.

### 31. An image-heavy feed uses too much memory.
Load images at display size, use a shared image loader with caching, and avoid holding bitmaps in state. Confirm with the Memory Profiler.

### 32. A paged list jumps to the top on returning from detail.
Create the paging Flow in the ViewModel with `cachedIn(viewModelScope)`. Do not build a new `Pager` during composition.

### 33. A test with an infinite loading animation is unreliable.
Set `mainClock.autoAdvance = false` and advance time yourself, then assert.

### 34. A background thread updates two states and the UI must see both together.
Wrap the writes in `Snapshot.withMutableSnapshot { }`, or better, combine them into one immutable UI state.

### 35. A search field should have focus when the screen opens.
```kotlin
val focus = remember { FocusRequester() }
TextField(query, onQueryChange, Modifier.focusRequester(focus))
LaunchedEffect(Unit) { focus.requestFocus() }
```

---

## Quick revision
1. State down, events up.
2. `remember` for recomposition, `rememberSaveable` for recreation.
3. No side effects in the composable body.
4. Give lazy items stable keys.
5. Read state as late and as low as possible.
6. Measure before optimising.
