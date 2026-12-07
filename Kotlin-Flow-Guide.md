# Kotlin Flow: Complete Guide + 20 Scenario-Based Interview Questions

A study guide covering cold and hot flows, builders, operators, context and `flowOn`, buffering, exception handling, cancellation, `StateFlow` / `SharedFlow`, Android usage, testing, internals, and 20 scenario-based interview questions.

## Table of Contents

**Part 1: Complete Guide**
1. [What is a Flow?](#1-what-is-a-flow)
2. [Flow versus the alternatives](#2-flow-versus-the-alternatives)
3. [Building blocks](#3-building-blocks)
4. [Context preservation and flowOn](#4-context-preservation-and-flowon)
5. [Operators](#5-operators)
6. [Buffering and backpressure](#6-buffering-and-backpressure)
7. [Exception handling](#7-exception-handling)
8. [Cancellation](#8-cancellation)
9. [Hot flows: StateFlow and SharedFlow](#9-hot-flows-stateflow-and-sharedflow)
10. [channelFlow and callbackFlow](#10-channelflow-and-callbackflow)
11. [Flow in Android UI](#11-flow-in-android-ui)
12. [Testing flows](#12-testing-flows)
13. [How Flow works internally](#13-how-flow-works-internally)
14. [Best practices](#14-best-practices)

**Part 2: [20 Scenario-Based Interview Questions](#part-2-20-scenario-based-interview-questions)**

**Appendix:** [A: 15 quick-fire questions](#appendix-a-15-quick-fire-concept-questions) · [B: cheat sheet](#appendix-b-cheat-sheet-which-operator-for-which-problem)

---

# Part 1: Complete Guide

## 1. What is a Flow?

- An **asynchronous stream of values over time**, built on coroutines: `Flow<T>`.
- A `suspend` function returns **one** value; a `Flow` can emit **many** values, one after another.
- Flow is **cold** by default: the code inside `flow { }` does nothing until someone **collects** it, and it runs **again for each collector**.
- It is **sequential** by default: producer, operators and collector all run in the **same coroutine**, one value at a time.
- It supports structured concurrency, cancellation and backpressure through suspension, with no extra library.

## 2. Flow versus the alternatives

| Tool | Values | Async | Notes |
|---|---|---|---|
| `suspend fun` | One | Yes | Single result |
| `Sequence` | Many | **No** (blocks the thread) | Lazy, synchronous |
| `Flow` | Many | Yes (suspends) | Cold stream, rich operators |
| `Channel` | Many | Yes | Hot queue; each item reaches one receiver |
| `LiveData` | Latest | Main-thread oriented | Android only, few operators |
| RxJava | Many | Yes | Heavier API, no structured concurrency |

## 3. Building blocks

### Builders

- `flow { emit(x) }`: the general builder; the block runs per collector.
- `flowOf(1, 2, 3)` and `list.asFlow()`: from fixed values.
- `channelFlow { send(x) }`: allows **concurrent** emission from several child coroutines.
- `callbackFlow { ... awaitClose { } }`: bridges listener / callback APIs.
- `MutableStateFlow` and `MutableSharedFlow`: hot flows you push values into.

### Terminal operators (they start collection)

- `collect { }`, `toList()`, `toSet()`, `first()`, `firstOrNull()`, `single()`, `last()`, `count()`, `reduce { }`, `fold(init) { }`.
- `launchIn(scope)`: collects in a new coroutine and returns a `Job` (pair with `onEach`).
- `stateIn(scope, started, initial)` and `shareIn(scope, started, replay)`: turn a cold flow into a hot one.

```kotlin
val numbers = flow {
    println("start")
    for (i in 1..3) { delay(100); emit(i) }
}
// Nothing has run yet: flows are cold
numbers.collect { println(it) }   // prints: start, 1, 2, 3
numbers.collect { println(it) }   // runs the whole block AGAIN
```

## 4. Context preservation and flowOn

- A flow runs in the **collector's context**. `flow { }` code executes on the thread of whoever collects.
- **Context preservation rule:** you must not `emit` from a different context than the collector. Wrapping `emit` in `withContext` throws `IllegalStateException: Flow invariant is violated`.
- Use **`flowOn(dispatcher)`** to change the context of everything **upstream** of it. Downstream is unaffected.
- `flowOn` inserts a **channel** between the two sides, so producer and collector then run in different coroutines.
- `channelFlow` is the alternative when you really need `withContext` or concurrent children.

```kotlin
// BAD: IllegalStateException (Flow invariant is violated)
val bad = flow { withContext(Dispatchers.IO) { emit(dao.load()) } }

// GOOD: upstream runs on IO, collector stays where it is (for example Main)
val good = flow { emit(dao.load()) }
    .map { it.toUi() }           // runs on IO too (it is upstream of flowOn)
    .flowOn(Dispatchers.IO)
    .onEach { render(it) }       // runs on the collector's dispatcher
```

## 5. Operators

| Group | Operators | What they do |
|---|---|---|
| Transform | `map`, `filter`, `transform`, `mapNotNull`, `onEach` | `transform` may emit zero, one or many values per input |
| Limit | `take`, `drop`, `takeWhile`, `dropWhile`, `first` | `take(n)` cancels upstream after n values |
| Accumulate | `scan` / `runningFold`, `reduce`, `fold` | `scan` emits every intermediate result |
| Deduplicate | `distinctUntilChanged`, `distinctUntilChangedBy` | Skip consecutive equal values |
| Combine | `zip`, `combine`, `merge` | `zip` pairs by index; `combine` uses the latest of each; `merge` interleaves |
| Flatten | `flatMapConcat`, `flatMapMerge`, `flatMapLatest` | Sequential / concurrent / cancel-previous |
| Timing | `debounce`, `sample`, `timeout` | `debounce` waits for quiet; `sample` emits latest per period |
| Buffering | `buffer`, `conflate`, `collectLatest`, `flowOn` | Decouple producer from a slow collector |
| Lifecycle | `onStart`, `onEach`, `onCompletion`, `onEmpty` | Side effects and start/end hooks |
| Errors | `catch`, `retry`, `retryWhen` | Handle or retry **upstream** failures |

- **Flatten choice:** `flatMapConcat` keeps order and runs one at a time; `flatMapMerge(concurrency)` runs concurrently and may reorder; `flatMapLatest` cancels the previous inner flow when a new value arrives.
- **combine vs zip:** `combine` re-emits whenever any source changes (after each has emitted once); `zip` waits for one value from **each** source per pair.

## 6. Buffering and backpressure

- Backpressure in Flow is **suspension**: `emit` suspends until the collector finishes the current value.
- By default a slow collector therefore slows the producer: total time is the **sum** of producer and collector work.

| Operator | Behaviour | Use when |
|---|---|---|
| `buffer(n)` | Producer runs ahead concurrently; values queue up to capacity n | Every value matters; collector is slow |
| `conflate()` | Drops intermediate values, collector sees the latest | Only the newest value matters (UI, sensors) |
| `collectLatest { }` | Cancels the running collector block when a new value arrives | Rendering or loading that becomes obsolete |
| `debounce(ms)` | Emits a value only after ms of silence | Search input |
| `sample(ms)` | Emits the latest value once per period | Rate limiting a fast stream |

```kotlin
sensor.readings()               // produces every 10 ms
    .conflate()                 // do not let the slow UI stall the sensor
    .collect { slowRender(it) } // takes 100 ms
```

## 7. Exception handling

- An exception in the producer or an operator **terminates the flow** and reaches the collector.
- **`catch { }`** handles exceptions from **upstream** only. Exceptions thrown inside `collect` or after the `catch` are **not** caught by it (this is exception transparency).
- You may `emit` a fallback value from inside `catch`, or rethrow.
- `retry(n) { predicate }` and `retryWhen { cause, attempt -> }` restart the **upstream**; return `true` to retry.
- `onCompletion { cause -> }` runs on success, failure and cancellation, like `finally`.
- Wrapping a whole `collect` in `try/catch` also works and additionally catches collector failures.
- Never swallow `CancellationException`.

```kotlin
repo.observe()
    .map<List<Item>, UiState> { UiState.Data(it) }
    .onStart { emit(UiState.Loading) }
    .catch { e -> emit(UiState.Error(e)) }   // upstream errors only
    .collect { render(it) }                  // a crash in render() is NOT caught above
```

## 8. Cancellation

- A flow is cancelled by cancelling the coroutine that collects it. There is no separate cancel API.
- `flow { }` checks for cancellation on every `emit`, and suspending calls such as `delay` also check.
- Some sources (`asFlow()`, `flowOf`) do **not** check on their own. For busy loops add **`.cancellable()`** or `currentCoroutineContext().ensureActive()`.
- `take(n)`, `first()` and `takeWhile` cancel the upstream flow when they are satisfied.

## 9. Hot flows: StateFlow and SharedFlow

| | Cold `Flow` | `StateFlow` | `SharedFlow` |
|---|---|---|---|
| Starts when | Collected | Always active once created | Always active once created |
| Per collector | Runs the block again | Shares one value | Shares one stream |
| Initial value | None | **Required** | None |
| Replay | n/a | Latest value only | Configurable (`replay = n`) |
| Equal values | Emitted | **Skipped** (conflated by equality) | Emitted |
| Completes | Yes | **Never** | **Never** |
| Typical use | Data pipelines, DB queries | UI state | Broadcast events |

- **`StateFlow`:** read the latest with `.value`; update atomically with `update { }`; collectors always get the current value first.
- **`MutableSharedFlow(replay, extraBufferCapacity, onBufferOverflow)`:** with no collectors and no replay, emitted events are **dropped**. `tryEmit` never suspends; `emit` suspends when the buffer is full.
- **`stateIn` / `shareIn`** convert a cold flow to hot. The `SharingStarted` policy decides when the upstream runs.

| SharingStarted | Upstream runs | Notes |
|---|---|---|
| `Eagerly` | Immediately, forever (until scope ends) | Wastes work if nobody observes |
| `Lazily` | From first subscriber, then forever | Never stops again |
| `WhileSubscribed(stopTimeoutMillis)` | While there is at least one subscriber (plus timeout) | Best default; **5_000** survives rotation |

## 10. channelFlow and callbackFlow

- **`channelFlow`:** a flow backed by a channel; use `send` and launch child coroutines for concurrent emission.
- **`callbackFlow`:** wraps callback APIs. Emit with **`trySend`** and finish with a mandatory **`awaitClose { }`** that unregisters the listener.
- Both are **buffered** by default, because there is a channel inside.

```kotlin
fun locations(): Flow<Location> = callbackFlow {
    val listener = LocationListener { trySend(it) }
    client.register(listener)
    awaitClose { client.unregister(listener) }   // runs on cancel or close
}
```

## 11. Flow in Android UI

- Expose **`StateFlow<UiState>`** from the ViewModel, built with `stateIn(viewModelScope, WhileSubscribed(5_000), initial)`.
- Collect in Views with **`repeatOnLifecycle(STARTED)`**; in Compose use **`collectAsStateWithLifecycle()`**.
- `collect` **never returns** for hot flows, so each stream needs its **own** `launch` inside `repeatOnLifecycle`.
- Avoid `lifecycleScope.launch { flow.collect { } }` alone: it keeps collecting while the app is in the background.
- `asLiveData()` and `asFlow()` bridge to older LiveData code.

```kotlin
viewLifecycleOwner.lifecycleScope.launch {
    viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
        launch { vm.user.collect { renderUser(it) } }
        launch { vm.feed.collect { renderFeed(it) } }
    }
}
```

## 12. Testing flows

- Use **`runTest`** (virtual time) so `delay` and `debounce` complete instantly.
- For finite flows: `toList()`, `first()` or the **Turbine** library (`flow.test { awaitItem() }`).
- For `StateFlow` (never completes): collect into a list inside **`backgroundScope`** with an `UnconfinedTestDispatcher`, so the collector is cancelled automatically at the end of the test.
- **Inject dispatchers** and replace `Dispatchers.Main` with `Dispatchers.setMain(testDispatcher)`.

## 13. How Flow works internally

### a) A Flow is just an interface with a suspend method

```kotlin
interface Flow<out T> { suspend fun collect(collector: FlowCollector<T>) }
fun interface FlowCollector<in T> { suspend fun emit(value: T) }
```

- `flow { }` creates an object whose `collect(collector)` runs your block with **the collector as the receiver**, so `emit(x)` is simply a **direct suspend call** to `collector.emit(x)`.
- There is no queue and no thread hop: emitting is like calling a function, which is why a flow is sequential and cold.

### b) Operators are decorators over the collector

```kotlin
fun <T, R> Flow<T>.myMap(f: suspend (T) -> R): Flow<R> = flow {
    collect { value -> emit(f(value)) }     // wraps the downstream collector
}
```

- Each operator returns a **new Flow** that, when collected, calls `collect` on its upstream with a collector that transforms and forwards the value.
- A terminal `collect` therefore builds a **chain of nested calls**: collector → operator → ... → `flow { }` block.
- Everything runs inside **one coroutine** (one continuation state machine), so a long chain adds no thread cost.

### c) Where channels appear

- `flowOn`, `buffer`, `conflate`, `channelFlow`, `callbackFlow` and `produceIn` introduce a **`Channel`** and a separate **producer coroutine**. This is why they decouple speed and allow a dispatcher change.
- Adjacent `flowOn` / `buffer` / `conflate` calls are **fused** into one channel to avoid extra overhead.
- `conflate` is a buffer with capacity 0 and `DROP_OLDEST` overflow behaviour.

### d) Context preservation check

- `flow { }` wraps the collector in a `SafeCollector`. On every `emit` it compares the current coroutine context with the collector's context and throws if they differ. That produces the "Flow invariant is violated" error.

### e) StateFlow and SharedFlow internals

- **`StateFlow`** keeps one atomic value plus a **slot per collector**. Setting `value` compares with `equals`; if different, it marks slots as having a pending update and resumes suspended collectors. Collectors see only the latest value (conflation).
- **`SharedFlow`** keeps a **buffer** holding `replay` + `extraBufferCapacity` items and a slot per subscriber that tracks its read index. A slow subscriber makes `emit` suspend, or drops values depending on `onBufferOverflow`.
- **`stateIn` / `shareIn`** launch a coroutine in the given scope that collects the upstream and pushes into the hot flow, and start or stop it according to the `SharingStarted` policy.

## 14. Best practices

- Keep flows **cold in repositories** and make them hot (`stateIn`) only at the ViewModel boundary.
- Prefer **immutable** state objects with `copy()` and `StateFlow.update { }`.
- Use `WhileSubscribed(5_000)` unless you have a reason not to.
- Put `catch` as close to the source as is useful and keep the outer stream alive.
- Use `flowOn` for threading instead of `withContext` inside `flow { }`.
- Use a `Channel` (or state with consumption) for one-time events, not a replayed `StateFlow`.
- Do not leave a hot `collect` without a lifecycle: always use `repeatOnLifecycle` or an owned scope.

---

# Part 2: 20 Scenario-Based Interview Questions

Each question gives a realistic situation, then the reasoning and the fix an interviewer expects to hear.

## Q1. The flow "does nothing"

> **Scenario.** A developer builds `val items = flow { println("loading"); emit(api.load()) }` and calls it from a function, but nothing prints and no request is sent. Later, two screens collect it and two requests are sent.

**Answer**

- Flows are **cold**: the block runs only when a terminal operator such as `collect` is called.
- It runs **once per collector**, so two collectors mean two executions and two network calls.
- Fix for "nothing happens": collect it (or `launchIn(scope)`). Fix for duplicates: share it with **`shareIn` / `stateIn`**.

```kotlin
val items = flow { println("loading"); emit(api.load()) }
items.collect { show(it) }      // runs now
items.collect { show(it) }      // runs again: second request

val shared = items.shareIn(
    viewModelScope, SharingStarted.WhileSubscribed(5_000), replay = 1)
```

*Follow-up: Is `flowOf(1, 2, 3)` cold too? (Yes, but it is cheap and deterministic.)*

## Q2. Two collectors trigger two database or network streams

> **Scenario.** A price ticker is opened over a WebSocket by `api.priceStream()`. The chart and the header both collect it, and the server now sees two connections per user.

**Answer**

- The cold flow opens **one connection per collector**.
- Convert it to a **hot, shared** flow with `shareIn` so many collectors share one upstream.
- Use `WhileSubscribed(5_000)` so the socket closes when nobody is watching, and `replay = 1` so late subscribers get the last price.

```kotlin
val prices: SharedFlow<Price> = api.priceStream()
    .shareIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), replay = 1)
// chart.collect { }  and  header.collect { }  now share ONE connection
```

*Follow-up: When would you choose stateIn instead? (When there is always a current value and equal values should be skipped.)*

## Q3. Crash: "Flow invariant is violated"

> **Scenario.** To read from disk on a background thread, a teammate wrote `flow { withContext(Dispatchers.IO) { emit(read()) } }`. It crashes at runtime.

**Answer**

- Flow forbids emitting from a context different from the collector's (**context preservation**).
- Do the work normally inside `flow { }` and move upstream execution with **`flowOn(Dispatchers.IO)`**.
- `flowOn` changes the context of everything **above** it; operators below it run in the collector context.
- If you truly need `withContext` inside, use `channelFlow` (which uses `send`) instead.

```kotlin
// BAD
val bad = flow { withContext(Dispatchers.IO) { emit(read()) } }

// GOOD
val good = flow { emit(read()) }.flowOn(Dispatchers.IO)

// Alternative
val alt = channelFlow { withContext(Dispatchers.IO) { send(read()) } }
```

*Follow-up: Which dispatcher runs `.map { }` placed after flowOn? (The collector's.)*

## Q4. Search-as-you-type that survives errors

> **Scenario.** A search box emits on every keystroke. Requirements: wait until typing pauses, ignore duplicates, cancel stale requests, show nothing for blank input, and keep the search working even after one request fails.

**Answer**

- **`debounce`** waits for a pause; **`distinctUntilChanged`** removes repeats.
- **`flatMapLatest`** cancels the previous request when a new query arrives.
- Put **`catch` inside** `flatMapLatest`, otherwise one failed request ends the whole outer stream.
- Convert to `StateFlow` with `stateIn` for the UI.

```kotlin
@OptIn(FlowPreview::class, ExperimentalCoroutinesApi::class)   // depends on library version
val results: StateFlow<List<Item>> = query
    .debounce(300)
    .map { it.trim() }
    .distinctUntilChanged()
    .flatMapLatest { q ->
        if (q.isEmpty()) flowOf(emptyList())
        else repo.search(q).catch { emit(emptyList()) }   // error stays inside
    }
    .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), emptyList())
```

*Follow-up: Difference between debounce and sample? (debounce waits for silence; sample emits the latest every period.)*

## Q5. catch does not catch my exception

> **Scenario.** The code has `.catch { showError() }` before `.collect { render(it) }`, yet an exception thrown in `render` still crashes the app.

**Answer**

- `catch` only handles exceptions from **upstream** operators and the producer, by design (exception transparency).
- An exception thrown in the **collector** (or in operators placed **after** `catch`) is not caught by it.
- Options: move the logic into `onEach { }` before `catch`, or wrap the whole `collect` in `try/catch`.

```kotlin
repo.observe()
    .onEach { render(it) }            // now upstream of catch
    .catch { showError(it) }
    .launchIn(scope)

// or
try { repo.observe().collect { render(it) } } catch (e: Exception) { showError(e) }
```

*Follow-up: Does catch handle CancellationException? (It should not; do not swallow cancellation.)*

## Q6. Retry a stream with exponential backoff

> **Scenario.** A socket-based flow occasionally drops. Retry up to 3 times, waiting 1 s, 2 s and 4 s, but only for I/O problems, not for bugs.

**Answer**

- Use **`retryWhen { cause, attempt -> }`**: return `true` to retry, `false` to give up and propagate.
- `attempt` starts at 0. Compute the delay from it and `delay()` before returning `true`.
- Filter by exception type so programming errors fail fast.
- After the final failure, add `catch` to show an error state.

```kotlin
api.stream()
    .retryWhen { cause, attempt ->
        if (cause is IOException && attempt < 3) {
            delay(1_000L shl attempt.toInt())     // 1 s, 2 s, 4 s
            true
        } else false
    }
    .catch { emit(StreamState.Failed(it)) }
```

*Follow-up: Difference between retry(n) and retryWhen? (retryWhen gives the cause and attempt, so you can delay and decide.)*

## Q7. A slow collector stalls a fast producer

> **Scenario.** A sensor emits every 10 ms but the UI takes 100 ms to render each reading. The app lags and the readings shown are always out of date.

**Answer**

- By default `emit` **suspends** until the collector finishes, so work is sequential: the producer is slowed down.
- **`conflate()`**: skip intermediate values and render only the latest (right for live UI data).
- **`collectLatest { }`**: cancel the in-progress render when a newer value arrives.
- **`buffer(n)`**: keep every value and let the producer run ahead (right when no value may be lost).

```kotlin
sensor.readings().conflate().collect { slowRender(it) }
sensor.readings().collectLatest { slowRender(it) }        // cancels old render
sensor.readings().buffer(64).collect { process(it) }      // keep all values
```

*Follow-up: What happens to total time with buffer? (Producer and collector overlap, so it approaches max rather than sum.)*

## Q8. Combine user and settings into one UI state

> **Scenario.** The screen needs data from `userRepo.user()` and `settingsRepo.settings()`, both flows. The UI should update whenever either changes.

**Answer**

- Use **`combine`**: it emits whenever any source changes, using the latest value of the others.
- `combine` emits only after **every** source has emitted at least once. If one never emits, the UI stays empty (use `onStart { emit(default) }` if needed).
- `zip` is wrong here: it pairs the n-th value of each and waits for both.
- `merge` is for streams of the same type.

```kotlin
val state: StateFlow<UiState> =
    combine(userRepo.user(), settingsRepo.settings()) { user, s -> UiState.Ready(user, s) }
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), UiState.Loading)
```

*Follow-up: Difference between combine and zip when one source emits faster? (zip pairs strictly; combine reuses the latest.)*

## Q9. Loading, success and error states from one flow

> **Scenario.** You must show a spinner first, then data whenever the database changes, and an error screen if loading fails.

**Answer**

- Map the data to a **sealed UiState**, add **`onStart { emit(Loading) }`**, and handle failure with **`catch { emit(Error) }`**.
- Specify the type parameters on `map` so the flow is a `Flow<UiState>` and not a `Flow<Success>`.
- The `catch` ends the stream after the error, so add `retry` or a manual refresh action if it should recover.

```kotlin
sealed interface UiState {
    object Loading : UiState
    data class Success(val items: List<Item>) : UiState
    data class Error(val cause: Throwable) : UiState
}

fun items(): Flow<UiState> = repo.observeItems()
    .map<List<Item>, UiState> { UiState.Success(it) }
    .onStart { emit(UiState.Loading) }
    .catch { emit(UiState.Error(it)) }
```

*Follow-up: Why does catch come after map? (So errors from both the source and the mapping are handled.)*

## Q10. StateFlow does not update the UI after list.add()

> **Scenario.** The ViewModel keeps a `MutableList` inside a `MutableStateFlow`, calls `list.add(item)` and re-assigns `_state.value = list`. The screen never updates.

**Answer**

- `StateFlow` skips a new value if it is **equal** to the current one. The same mutated instance is equal to itself, so nothing is emitted.
- Always publish a **new immutable value** (`copy`, `+`, `toList()`).
- Use **`update { }`** for atomic read-modify-write so concurrent updates do not overwrite each other.

```kotlin
// BAD: same instance, equals() is true, nothing emitted
list.add(item); _state.value = list

// GOOD
_state.update { it.copy(items = it.items + item) }
```

*Follow-up: Why is `_state.value = _state.value.copy(...)` risky? (It is not atomic; two coroutines can lose an update.)*

## Q11. One-time events fire twice or get lost

> **Scenario.** The ViewModel sends "show snackbar" through a `StateFlow`. After rotation the snackbar appears again; when switching to a plain `SharedFlow` an event emitted during rotation is missed.

**Answer**

- `StateFlow` **replays its latest value**, so a consumed event is delivered again to the new collector.
- `MutableSharedFlow` with no replay and no collector **drops** the event.
- **`Channel` + `receiveAsFlow()`** buffers events until a collector arrives and delivers each **once**.
- Alternative: store the event in state and have the UI call `onEventHandled()` to clear it.

```kotlin
private val _events = Channel<UiEvent>(Channel.BUFFERED)
val events: Flow<UiEvent> = _events.receiveAsFlow()

fun onSaved() { viewModelScope.launch { _events.send(UiEvent.ShowSnackbar("Saved")) } }
```

*Follow-up: What if the screen has two collectors of the channel? (Each event goes to only one of them.)*

## Q12. The second collect never runs

> **Scenario.** A fragment collects two ViewModel flows one after another in the same coroutine. Only the first stream updates the UI.

**Answer**

- `collect` on a `StateFlow` or `SharedFlow` **never returns**, so the code after it is unreachable.
- Launch **each collection in its own coroutine**, inside `repeatOnLifecycle(STARTED)`.
- This also stops collection when the UI is not visible, saving battery.

```kotlin
// BAD: second line is never reached
vm.user.collect { renderUser(it) }
vm.feed.collect { renderFeed(it) }

// GOOD
viewLifecycleOwner.lifecycleScope.launch {
    viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
        launch { vm.user.collect { renderUser(it) } }
        launch { vm.feed.collect { renderFeed(it) } }
    }
}
```

*Follow-up: Is there a shorter way? (`onEach { }.launchIn(this)` for each flow.)*

## Q13. Wrapping a callback-based SDK as a Flow

> **Scenario.** A location SDK delivers updates to a listener. You must expose `Flow<Location>` with no leaked listeners when the screen closes.

**Answer**

- Use **`callbackFlow`**. Emit with **`trySend`** (non-suspending) and finish with **`awaitClose { unregister }`**.
- `awaitClose` suspends until the flow is cancelled or closed, then runs cleanup. Omitting it throws an exception and would leak the listener.
- The internal channel is buffered; add `.conflate()` if only the latest location matters.

```kotlin
fun locations(): Flow<Location> = callbackFlow {
    val listener = LocationListener { trySend(it) }
    client.register(listener)
    awaitClose { client.unregister(listener) }
}.conflate()
```

*Follow-up: channelFlow versus callbackFlow? (callbackFlow requires awaitClose and targets callbacks.)*

## Q14. Poll an API every 10 seconds only while the screen is visible

> **Scenario.** A status screen must refresh every 10 s, but polling must stop in the background and resume when the user returns.

**Answer**

- Build the poller as a cold flow with a `while (true)` loop: `emit`, then `delay`. Both are cancellation points.
- Share it with **`stateIn(..., WhileSubscribed(5_000))`**: the loop runs only while a collector exists, and stops 5 s after the last one leaves.
- Collect with `repeatOnLifecycle(STARTED)` so the UI collector disappears in the background.
- Catch network errors inside the loop and rethrow `CancellationException`.

```kotlin
fun poll(): Flow<Status> = flow {
    while (true) {
        try { emit(Status.Ok(api.status())) }
        catch (e: CancellationException) { throw e }
        catch (e: IOException) { emit(Status.Offline) }
        delay(10_000)
    }
}

val status = poll()
    .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), Status.Loading)
```

*Follow-up: Why not use a Timer or Handler? (They are not tied to collection or cancellation.)*

## Q15. Fetch 500 details with limited concurrency, order matters or not

> **Scenario.** You have 500 ids and need the detail for each. The server allows only 8 parallel requests.

**Answer**

- **`flatMapMerge(concurrency = 8)`** runs up to 8 inner flows at once. Results arrive in **completion order**.
- **`flatMapConcat`** keeps order but runs one at a time (slow).
- If order matters and you still want parallelism, process in chunks with `async` and `awaitAll()`, or sort the results by id afterwards.

```kotlin
// Unordered, 8 at a time
val details = ids.asFlow()
    .flatMapMerge(concurrency = 8) { id -> flow { emit(api.fetch(id)) } }
    .toList()

// Ordered, 8 at a time
val ordered = coroutineScope {
    ids.chunked(8).flatMap { chunk -> chunk.map { async { api.fetch(it) } }.awaitAll() }
}
```

*Follow-up: What is the default concurrency of flatMapMerge? (16, from DEFAULT_CONCURRENCY.)*

## Q16. Show cached data instantly, then refresh from the network

> **Scenario.** An offline-first list should render the local database immediately, update when the network replies, and keep working without internet.

**Answer**

- Make the **database the single source of truth**: expose `dao.observeAll()` as a Flow (Room re-emits on every change).
- Provide a separate `suspend fun refresh()` that writes the network result into the DB. The DB emission updates the UI automatically.
- Handle refresh errors separately (snackbar), so a failed refresh never clears the cached list.

```kotlin
class Repo(private val dao: ItemDao, private val api: Api) {
    fun items(): Flow<List<Item>> = dao.observeAll()           // source of truth
    suspend fun refresh() { dao.upsert(api.fetchItems()) }     // DB change re-emits
}

init {
    viewModelScope.launch {
        try { repo.refresh() }
        catch (e: IOException) { _events.send(UiEvent.ShowSnackbar("Offline")) }
    }
}
```

*Follow-up: What if you used `flow { emit(cache); emit(network) }` instead? (No live updates and error handling gets messy.)*

## Q17. Testing a ViewModel flow with debounce

> **Scenario.** A test must verify that the search state goes Loading → Results after a 300 ms debounce, without real waiting, and the test must not hang on a StateFlow.

**Answer**

- Use **`runTest`**: virtual time makes `debounce` and `delay` instant; use `advanceTimeBy` / `advanceUntilIdle`.
- `StateFlow` never completes, so `toList()` would hang. Collect it in **`backgroundScope`** with an `UnconfinedTestDispatcher(testScheduler)`; it is cancelled at the end of the test.
- Or use **Turbine**: `test { awaitItem() ... cancelAndIgnoreRemainingEvents() }`.
- Replace `Dispatchers.Main` with `setMain` and inject dispatchers into repositories.

```kotlin
@Test fun searchEmitsResults() = runTest {
    val values = mutableListOf<UiState>()
    backgroundScope.launch(UnconfinedTestDispatcher(testScheduler)) {
        vm.state.toList(values)
    }

    vm.onQueryChanged("kotlin")
    advanceTimeBy(301)                       // debounce passes in virtual time
    runCurrent()

    assertEquals(UiState.Loading, values.first())
    assertTrue(values.last() is UiState.Results)
}
```

*Follow-up: StandardTestDispatcher versus UnconfinedTestDispatcher? (Controlled queue versus eager execution.)*

## Q18. toList() on a StateFlow hangs forever

> **Scenario.** A unit test calls `state.toList()` and never finishes; another call to `state.collect { }` blocks the code after it.

**Answer**

- `StateFlow` and `SharedFlow` **never complete**, so terminal operators that wait for completion (`toList`, `collect`, `last`, `count`) suspend forever.
- Use operators that finish by themselves: **`first()`**, `first { predicate }`, `take(n).toList()`, `takeWhile`.
- Add `withTimeout` in tests as a safety net so a hang becomes a clear failure.

```kotlin
state.toList()                              // hangs: never completes
val now  = state.first()                    // current value
val done = state.first { it is Success }    // wait until the condition is true
val three = state.take(3).toList()          // finite
val safe = withTimeout(2_000) { state.first { it is Success } }
```

*Follow-up: Why does first() on a cold flow complete but toList() on a StateFlow does not? (first cancels upstream itself.)*

## Q19. Battery drains although no screen is open

> **Scenario.** A repository exposes `api.prices().shareIn(appScope, SharingStarted.Eagerly, 1)`. Profiling shows the socket stays connected even when the user is on a different screen or the app is in the background.

**Answer**

- `Eagerly` starts the upstream immediately and **never stops** it while the scope lives (the whole process for an app scope). `Lazily` starts on the first subscriber but also never stops.
- Use **`WhileSubscribed(stopTimeoutMillis)`** so the upstream is cancelled when the last subscriber leaves.
- Keep `replay = 1` so the next subscriber instantly gets the last value, and choose the timeout to avoid reconnect churn.

```kotlin
// Runs forever
val prices = api.prices().shareIn(appScope, SharingStarted.Eagerly, replay = 1)

// Runs only while somebody listens
val prices = api.prices()
    .shareIn(appScope, SharingStarted.WhileSubscribed(5_000), replay = 1)
```

*Follow-up: Does the replay cache survive when the upstream stops? (Yes, unless you call resetReplayCache.)*

## Q20. Prevent double-tap navigation

> **Scenario.** Users tap a button twice quickly and the next screen opens twice. `debounce` delays navigation for every tap, which feels slow. What do you want instead?

**Answer**

- You want **throttleFirst**: handle the first click immediately and ignore the ones within a time window.
- Flow has no built-in `throttleFirst`. `debounce` waits and emits the **last** value; `sample` emits the latest per period; neither matches.
- Write a small custom operator with a timestamp, or guard the click handler in the ViewModel.

```kotlin
fun <T> Flow<T>.throttleFirst(windowMs: Long): Flow<T> = flow {
    var last = 0L
    collect { value ->
        val now = System.nanoTime() / 1_000_000
        if (now - last >= windowMs) { last = now; emit(value) }
    }
}

clicks.throttleFirst(600).onEach { navigate() }.launchIn(viewModelScope)
```

*Follow-up: Which one for a search box, debounce or throttleFirst? (debounce, because the last value matters.)*

---

# Appendix A: 15 Quick-Fire Concept Questions

| Question | Short answer |
|---|---|
| 1. What is a cold flow? | Its code runs only when collected, and again for each collector. |
| 2. Flow vs Sequence? | Both are lazy; Sequence blocks the thread, Flow can suspend and is cancellable. |
| 3. Flow vs Channel? | Flow is a cold stream per collector; Channel is a hot queue where each item reaches one receiver. |
| 4. StateFlow vs SharedFlow? | StateFlow: always has a value, replays the latest, skips equal values. SharedFlow: configurable replay and buffer, emits every value. |
| 5. What does flowOn do? | Changes the context of upstream operators only, by inserting a channel. |
| 6. Why can't emit be wrapped in withContext? | Context preservation: emit must happen in the collector's context, otherwise "Flow invariant is violated". |
| 7. catch vs try/catch around collect? | `catch` handles upstream errors only; try/catch also catches errors thrown in the collector. |
| 8. buffer vs conflate vs collectLatest? | Keep all values concurrently; keep only the latest; cancel the running block on a new value. |
| 9. map vs transform? | `map` is one-to-one; `transform` can emit zero, one or many values. |
| 10. combine vs zip vs merge? | Latest of each source; strict pairs; interleave same-type streams. |
| 11. flatMapConcat vs Merge vs Latest? | Sequential and ordered; concurrent and unordered; cancel the previous inner flow. |
| 12. What is SharingStarted? | Policy for when the upstream of `stateIn` / `shareIn` runs: Eagerly, Lazily, WhileSubscribed. |
| 13. Why WhileSubscribed(5000)? | Stops upstream shortly after the UI leaves but survives short gaps like rotation. |
| 14. How do you cancel a flow? | Cancel the collecting coroutine; `take` and `first` also cancel upstream when satisfied. |
| 15. How does Flow work internally? | `collect` calls the block with a `FlowCollector`; `emit` is a direct suspend call; operators are decorators; channels appear only with `flowOn` / `buffer` / `conflate`. |

# Appendix B: Cheat Sheet: Which Operator For Which Problem

| Problem | Tool |
|---|---|
| Nothing happens / need to start a flow | Terminal operator: `collect`, `launchIn`, `first`, `toList` |
| Share one upstream among many collectors | `shareIn` / `stateIn` with `WhileSubscribed(5_000)` |
| Run upstream on another thread | `flowOn(Dispatchers.IO)` |
| Search as you type | `debounce` + `distinctUntilChanged` + `flatMapLatest` (+ `catch` inside) |
| Combine several sources into one state | `combine(...)` + `stateIn` |
| Slow collector, only latest matters | `conflate()` or `collectLatest` |
| Slow collector, every value matters | `buffer(n)` |
| Loading / Success / Error | `map` + `onStart { emit(Loading) }` + `catch { emit(Error) }` |
| Retry with delay | `retryWhen { cause, attempt -> }` |
| Bounded parallel work | `flatMapMerge(concurrency = n)` |
| Callbacks to Flow | `callbackFlow` + `trySend` + `awaitClose` |
| One-time events | `Channel` + `receiveAsFlow()` |
| Ignore rapid repeat clicks | Custom `throttleFirst` |
| Wait for a StateFlow condition | `first { predicate }` (with `withTimeout` in tests) |
| Collect safely in UI | `repeatOnLifecycle(STARTED)` / `collectAsStateWithLifecycle()` |

---

*Note: code snippets are illustrative; placeholder APIs such as `api`, `repo`, `dao` and `client` stand in for your own classes. `debounce` and `flatMapLatest` may require `@OptIn` annotations depending on your kotlinx.coroutines version.*
