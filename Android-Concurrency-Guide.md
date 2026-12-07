# Concurrency in Android: Complete Guide

A complete guide to concurrency on Android: the threading model, `Handler` / `Looper`, executors, legacy APIs, Kotlin Coroutines and Flow, lifecycle-aware work, background work with WorkManager and services, synchronization, testing, debugging, plus 20 scenario-based interview questions.

## Table of Contents

1. [Why concurrency matters](#1-why-concurrency-matters)
2. [Core concepts](#2-core-concepts)
3. [The Android threading model](#3-the-android-threading-model)
4. [Handler, Looper and MessageQueue](#4-handler-looper-and-messagequeue)
5. [Java threads and Executors](#5-java-threads-and-executors)
6. [Legacy APIs you will still meet](#6-legacy-apis-you-will-still-meet)
7. [Kotlin Coroutines](#7-kotlin-coroutines)
8. [Flow, StateFlow and SharedFlow](#8-flow-stateflow-and-sharedflow)
9. [Lifecycle-aware concurrency](#9-lifecycle-aware-concurrency)
10. [Concurrency in Jetpack Compose](#10-concurrency-in-jetpack-compose)
11. [Background work: WorkManager, services and alarms](#11-background-work-workmanager-services-and-alarms)
12. [Synchronization and thread safety](#12-synchronization-and-thread-safety)
13. [Database and network concurrency](#13-database-and-network-concurrency)
14. [Architecture patterns](#14-architecture-patterns)
15. [Testing concurrent code](#15-testing-concurrent-code)
16. [Debugging and performance](#16-debugging-and-performance)
17. [Common pitfalls](#17-common-pitfalls)
18. [Best practices checklist](#18-best-practices-checklist)
19. [20 scenario-based interview questions](#19-20-scenario-based-interview-questions)
20. [Appendix: quick-fire questions and cheat sheet](#20-appendix-quick-fire-questions-and-cheat-sheet)

---

## 1. Why concurrency matters

- Every app process has one **main thread** (also called the **UI thread**). It draws the screen, dispatches touch events and runs lifecycle callbacks.
- The screen refreshes about every **16.6 ms at 60 Hz** (about 8.3 ms at 120 Hz). If the main thread is busy longer than a frame, the user sees **jank** (dropped frames).
- If the main thread is blocked for about **5 seconds** while handling input, Android raises an **ANR** (Application Not Responding). Broadcast receivers get roughly 10 seconds in the foreground.
- **Rule 1:** never do network, disk, database or heavy CPU work on the main thread.
- **Rule 2:** touch UI only from the main thread. Updating a view from another thread throws `CalledFromWrongThreadException`.
- Concurrency is how you obey both rules: move slow work to background threads, then return results to the main thread.

## 2. Core concepts

| Term | Meaning |
|---|---|
| **Process** | Your app's isolated memory space and runtime. |
| **Thread** | An independent line of execution inside a process; threads share the same memory. |
| **Concurrency** | Several tasks are *in progress* at the same time (possibly interleaved on one core). |
| **Parallelism** | Several tasks are *literally running* at the same time on different CPU cores. |
| **Race condition** | The result depends on the timing of two threads touching shared data. |
| **Deadlock** | Two or more threads wait for each other forever. |
| **Atomicity** | An operation happens completely or not at all (`count++` is **not** atomic). |
| **Visibility** | A write by one thread may not be seen by another without synchronization. |
| **Thread safety** | Code behaves correctly when called from multiple threads at once. |
| **Blocking** | The thread is held and cannot do anything else while waiting. |
| **Suspending** | The coroutine pauses, but its thread is released for other work. |

- **Immutability is the cheapest form of thread safety:** data that never changes can be shared freely.
- **CPU-bound work** (parsing, sorting, image processing) is limited by cores. **I/O-bound work** (network, disk) mostly waits, so it can use many more threads.

## 3. The Android threading model

- **Main (UI) thread:** runs `Activity` / `Fragment` lifecycle, input, layout and drawing, and by default `Service` and `BroadcastReceiver` callbacks.
- **RenderThread:** performs hardware-accelerated drawing off the main thread.
- **Binder threads:** a small pool that receives incoming IPC calls (for example from system services). Code running there is **not** on the main thread.
- **Your background threads:** created by you or by libraries (coroutine dispatchers, OkHttp, Room, WorkManager).
- The UI toolkit is **not thread-safe**; it expects all view access on the main thread.
- Check which thread you are on: `Looper.myLooper() == Looper.getMainLooper()`.

```kotlin
fun assertMainThread() {
    check(Looper.myLooper() == Looper.getMainLooper()) { "Must be called on the main thread" }
}
```

## 4. Handler, Looper and MessageQueue

- A **Looper** is an endless loop attached to a thread. It takes messages from that thread's **MessageQueue** and runs them one by one.
- The main thread already has a Looper. Background threads do not, unless you create one (`Looper.prepare()` / `Looper.loop()`, or use **`HandlerThread`**).
- A **Handler** posts `Runnable`s or `Message`s to a Looper's queue, so code runs on that thread.
- `runOnUiThread { }` and `view.post { }` are conveniences built on the same mechanism.
- **`Dispatchers.Main`** in coroutines is implemented on top of this main-thread Handler.

```kotlin
// Hop from a background thread back to the main thread
Thread {
    val text = loadFromNetwork()                        // background thread
    Handler(Looper.getMainLooper()).post {
        textView.text = text                            // main thread
    }
}.start()

// A background thread with its own Looper
val thread = HandlerThread("worker").apply { start() }
val handler = Handler(thread.looper)
handler.post { doWorkSerially() }                       // tasks run one at a time, in order
// later: thread.quitSafely()
```

- Posting delayed work: `handler.postDelayed({ }, 1000)`. Remove pending callbacks in `onDestroy` to avoid leaks.
- The no-argument `Handler()` constructor is deprecated; always pass a `Looper`.

## 5. Java threads and Executors

- Creating a raw `Thread` per task is expensive (memory, scheduling) and hard to cancel.
- A **thread pool** reuses a fixed set of threads.

| Factory | Behaviour | Use for |
|---|---|---|
| `newFixedThreadPool(n)` | n threads, unbounded queue | Steady, bounded parallelism |
| `newCachedThreadPool()` | Grows on demand, reuses idle threads | Many short tasks (risk: unbounded threads) |
| `newSingleThreadExecutor()` | One thread, FIFO order | Serializing work |
| `newScheduledThreadPool(n)` | Delayed / periodic tasks | Timers |

```kotlin
val executor = Executors.newFixedThreadPool(4)

executor.execute { heavyWork() }

val future: Future<Int> = executor.submit<Int> { compute() }
val result = future.get()            // BLOCKS the calling thread: never do this on main

executor.shutdown()                  // release threads when finished
```

- `CompletableFuture` chains async steps in Java style (`supplyAsync(...).thenApply(...)`).
- You must still marshal results back to the main thread, handle cancellation and tie work to lifecycle yourself. This is why coroutines replaced executors for most app code.

## 6. Legacy APIs you will still meet

| API | Status | Replacement |
|---|---|---|
| `AsyncTask` | **Deprecated** (API 30) | Coroutines |
| `IntentService` | **Deprecated** (API 30) | WorkManager |
| `JobIntentService` | Deprecated | WorkManager |
| `Loader` / `AsyncTaskLoader` | Deprecated | ViewModel + Flow |
| `Handler()` without Looper | Deprecated | `Handler(Looper.getMainLooper())` |
| `LiveData` | Still supported | `StateFlow` (new code), LiveData is fine in existing code |
| RxJava | Still used in large codebases | Coroutines and Flow |

- **RxJava:** `Observable`, `Single`, `subscribeOn(Schedulers.io())`, `observeOn(AndroidSchedulers.mainThread())`. Powerful operators, but you must dispose subscriptions manually (`CompositeDisposable`) and it has no structured concurrency.
- Migration path: `kotlinx-coroutines-rx3` provides `await()`, `asFlow()` and `rxSingle { }` bridges.

## 7. Kotlin Coroutines

Coroutines are the recommended way to do asynchronous work in Android.

### 7.1 Key ideas

- A coroutine is a **lightweight, suspendable** unit of work. Thousands can run on a few threads.
- **`suspend`** functions can pause without blocking their thread; they do not move work to another thread by themselves.
- You write asynchronous code in **sequential style**, with no callbacks.

```kotlin
class ProfileViewModel(private val repo: ProfileRepo) : ViewModel() {
    private val _state = MutableStateFlow<UiState>(UiState.Loading)
    val state: StateFlow<UiState> = _state

    fun load() {
        viewModelScope.launch {                       // starts on Main
            _state.value = UiState.Data(repo.fetch()) // suspends; main thread stays free
        }
    }
}

class ProfileRepo(private val api: Api) {
    suspend fun fetch(): Profile = withContext(Dispatchers.IO) {   // main-safe
        api.getProfile()
    }
}
```

### 7.2 Builders

| Builder | Returns | Use for |
|---|---|---|
| `launch { }` | `Job` | Fire-and-forget |
| `async { }` | `Deferred<T>` | Concurrent work with a result (`await()`) |
| `withContext(d) { }` | `T` | Switch dispatcher and return |
| `coroutineScope { }` | `T` | Group children; one failure cancels all |
| `supervisorScope { }` | `T` | Group children; failures are independent |
| `runBlocking { }` | `T` | Tests and `main()` only; **never on the UI thread** |

### 7.3 Dispatchers

| Dispatcher | Threads | Use for |
|---|---|---|
| `Dispatchers.Main` | The UI thread | UI updates, light work |
| `Dispatchers.Main.immediate` | UI thread, no re-dispatch if already there | `viewModelScope` default |
| `Dispatchers.IO` | Shared pool, up to **64** threads | Network, disk, DB, blocking calls |
| `Dispatchers.Default` | Threads = CPU cores (min 2) | CPU-heavy work |
| `Dispatchers.Unconfined` | Caller thread, then wherever it resumes | Rare, tests |
| `limitedParallelism(n)` | A capped view of another dispatcher | Matching a DB or connection pool |

- `IO` and `Default` share one underlying pool, so switching between them is often free.
- **Main-safety rule:** a `suspend` function should be safe to call from the main thread. Do the `withContext(IO)` **inside** the repository, so callers need not know.

### 7.4 Scopes in Android

| Scope | Lifetime |
|---|---|
| `viewModelScope` | Until the ViewModel is cleared (survives rotation) |
| `lifecycleScope` | Until the Activity / Fragment lifecycle is destroyed |
| `viewLifecycleOwner.lifecycleScope` | Fragment's view lifecycle |
| `rememberCoroutineScope()` | The composition (Compose) |
| Application scope (`CoroutineScope(SupervisorJob() + ...)`) | The process; for work that must outlive screens |
| `GlobalScope` | **Avoid**: unbounded, leaks work |

### 7.5 Sequential versus parallel

```kotlin
// Sequential: dependent calls (B needs A)
suspend fun loadAccount(): Account {
    val token = auth.login()
    val user  = api.getUser(token)
    return Account(user, api.getOrders(user.id))
}

// Parallel: independent calls
suspend fun loadScreen(): Screen = coroutineScope {
    val user = async { api.getUser() }
    val feed = async { api.getFeed() }
    Screen(user.await(), feed.await())      // total time is about max(t1, t2)
}
```

- **Trap:** `async { a() }.await()` followed by `async { b() }.await()` is **sequential**. Start all `async` blocks first, then `await()`.
- Use `supervisorScope` when one failing call must not cancel the others.
- Limit parallelism with a `Semaphore`, `limitedParallelism(n)` or `flatMapMerge(concurrency = n)`.

### 7.6 Structured concurrency

- Every coroutine has a **parent**; a parent waits for its children.
- **Cancelling a parent cancels all children.**
- **A failing child cancels its parent** and siblings, unless a `SupervisorJob` / `supervisorScope` is used.
- This is what prevents leaked work when a screen closes.

### 7.7 Cancellation

- Cancellation is **cooperative**: coroutines must suspend or check.
- Suspend functions in kotlinx.coroutines (`delay`, `withContext`, `await`, ...) check for cancellation.
- In tight loops call `ensureActive()` or `yield()`.
- Cancellation is delivered as `CancellationException`. **Never swallow it** with a bare `catch (e: Exception)`; rethrow it.
- Cleanup that must suspend goes in `finally { withContext(NonCancellable) { ... } }`.
- `withTimeout(ms)` throws `TimeoutCancellationException`; `withTimeoutOrNull(ms)` returns `null`.

### 7.8 Exception handling

- `launch`: exceptions propagate to the parent immediately. A `try/catch` **around** `launch { }` does not catch them; put it **inside**.
- `async`: the exception is held and thrown at `await()`.
- `CoroutineExceptionHandler` works only on **root** coroutines and is a last-resort logger.

```kotlin
viewModelScope.launch {
    try {
        _state.value = UiState.Data(repo.fetch())
    } catch (e: CancellationException) {
        throw e                                   // keep cancellation working
    } catch (e: IOException) {
        _state.value = UiState.Error(e)
    }
}
```

## 8. Flow, StateFlow and SharedFlow

- **`Flow<T>`** is a **cold** asynchronous stream: it runs only when collected, once per collector.
- Operators: `map`, `filter`, `debounce`, `distinctUntilChanged`, `combine`, `flatMapLatest`, `catch`, `retryWhen`, `onStart`.
- **`flowOn(dispatcher)`** changes the context of everything **upstream**. Never wrap `emit` in `withContext`.

| Type | Hot or cold | Behaviour | Use for |
|---|---|---|---|
| `Flow` | Cold | Runs per collector | Repository streams, Room queries |
| `StateFlow` | Hot | Always has a value; replays latest; skips equal values | UI state |
| `SharedFlow` | Hot | Configurable replay and buffer | Broadcast events |
| `Channel` | Hot | Queue; each item goes to one receiver | One-time events |

```kotlin
// Repository: cold, Room re-emits on every change
fun observeUsers(): Flow<List<User>> = dao.observeAll().flowOn(Dispatchers.IO)

// ViewModel: turn into UI state
val users: StateFlow<List<User>> = repo.observeUsers()
    .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), emptyList())
```

- **`WhileSubscribed(5_000)`** keeps the upstream running while the UI is visible and for 5 seconds after, so rotation does not restart it.
- **One-time events** (navigation, snackbar): use a `Channel` with `receiveAsFlow()`, not a replayed `StateFlow`.
- **`StateFlow` skips equal values:** always publish a **new immutable object** (`copy`), and update with `_state.update { }`.
- Hot flows never complete, so `collect` never returns: launch each collection in its own coroutine.

See the separate Kotlin Flow guide for operators, buffering and internals.

## 9. Lifecycle-aware concurrency

- Work started in a screen must stop when the screen can no longer show it.
- **Views:** collect with `repeatOnLifecycle(STARTED)` so collection stops in the background.

```kotlin
viewLifecycleOwner.lifecycleScope.launch {
    viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
        launch { vm.state.collect { render(it) } }
        launch { vm.events.collect { handle(it) } }     // each stream in its own coroutine
    }
}
```

- `lifecycleScope.launch { flow.collect { } }` alone keeps collecting until the lifecycle is **destroyed**, including in the background.
- **ViewModel** work in `viewModelScope` survives configuration changes.
- Work that must outlive the screen needs an **application scope** or **WorkManager** (section 11).
- Never keep a reference to an `Activity`, `Fragment` or `View` in a coroutine that outlives it, or in a ViewModel.
- `Lifecycle.State.STARTED` is the usual choice for UI collection; use `RESUMED` only for resumed-only behaviour.

## 10. Concurrency in Jetpack Compose

- **Composable functions can run often and on any recomposition.** Never launch coroutines or do side effects directly in the composable body.

| API | Use for |
|---|---|
| `LaunchedEffect(key)` | Run a suspend block when entering composition; restarts when `key` changes; cancelled on exit |
| `rememberCoroutineScope()` | Launch from event handlers (click) |
| `DisposableEffect(key)` | Register and unregister listeners |
| `produceState` | Convert non-Compose async data into `State` |
| `snapshotFlow { }` | Turn Compose state reads into a `Flow` |
| `rememberUpdatedState` | Use the latest lambda inside a long-running effect |
| `collectAsStateWithLifecycle()` | Collect a `Flow` into state, lifecycle-aware |

```kotlin
@Composable
fun UserScreen(vm: UserViewModel = hiltViewModel()) {
    val state by vm.state.collectAsStateWithLifecycle()
    val scope = rememberCoroutineScope()
    val snackbar = remember { SnackbarHostState() }

    LaunchedEffect(Unit) {                         // one-time collection of events
        vm.events.collect { snackbar.showSnackbar(it.message) }
    }

    Button(onClick = { scope.launch { vm.refresh() } }) { Text("Refresh") }
}
```

- `LaunchedEffect(Unit)` runs once per composition; use meaningful keys (for example a user id) so it restarts exactly when needed.
- Heavy computation inside a composable blocks the main thread; compute in the ViewModel on `Default` and expose state.

## 11. Background work: WorkManager, services and alarms

Coroutines and threads die when the **process** dies. Pick the right API for work that must survive.

| Need | Use |
|---|---|
| Short work while the screen is on | Coroutines in `viewModelScope` |
| Must finish even if the app closes, deferrable (upload, sync, backup) | **WorkManager** |
| Long, user-visible work (music, navigation, calls) | **Foreground service** with notification |
| Exact time (alarm clock, calendar reminder) | `AlarmManager` (exact alarm permission rules apply) |
| Reacting to a system event briefly | `BroadcastReceiver` (+ `goAsync()` or WorkManager) |

### WorkManager

- Guaranteed execution, retries with backoff, constraints (network, charging, idle, storage), chaining, unique work, survives app restarts and reboots.
- `OneTimeWorkRequest`, `PeriodicWorkRequest` (minimum interval **15 minutes**), expedited work for short urgent tasks.
- `CoroutineWorker` lets you write the work as a suspend function.

```kotlin
class SyncWorker(ctx: Context, params: WorkerParameters) : CoroutineWorker(ctx, params) {
    override suspend fun doWork(): Result = try {
        repo.sync()
        Result.success()
    } catch (e: IOException) {
        Result.retry()                              // exponential backoff by default
    }
}

val request = OneTimeWorkRequestBuilder<SyncWorker>()
    .setConstraints(Constraints.Builder().setRequiredNetworkType(NetworkType.CONNECTED).build())
    .setBackoffCriteria(BackoffPolicy.EXPONENTIAL, 30, TimeUnit.SECONDS)
    .build()

WorkManager.getInstance(context)
    .enqueueUniqueWork("sync", ExistingWorkPolicy.KEEP, request)   // avoids duplicates
```

### Services

- A plain `Service` runs on the **main thread**; you must move work off it yourself.
- **Foreground service:** shows an ongoing notification; required for long user-visible tasks; recent Android versions require a declared foreground service type and restrict starting them from the background.
- **Bound service:** for in-process or cross-process clients (IPC).

### Platform limits

- **Doze** and **App Standby** defer jobs, alarms and network when the device is idle.
- Background execution limits (Android 8+) stop background services soon after the app leaves the foreground.
- WorkManager and foreground services are the supported ways to cooperate with these limits.

## 12. Synchronization and thread safety

When several threads or coroutines share **mutable** state, you must protect it.

```kotlin
var count = 0
coroutineScope {
    repeat(100) { launch(Dispatchers.Default) { repeat(1000) { count++ } } }
}
// count is NOT 100000: read-modify-write races
```

| Tool | Guarantees | Notes |
|---|---|---|
| **Immutability** (`val`, `data class`, `copy`) | No shared mutation | Preferred |
| **Confinement** (one thread / `limitedParallelism(1)`) | Only one thread touches the data | Simple and fast |
| **`Mutex`** (`withLock`) | Mutual exclusion, **suspends** | Not reentrant |
| **`AtomicInteger`, `AtomicReference`** | Atomic single operations | Lock-free |
| **`MutableStateFlow.update { }`** | Atomic read-modify-write | UI state |
| **`@Volatile`** | **Visibility** only, not atomicity | Flags like `isRunning` |
| **`synchronized`, `ReentrantLock`** | Mutual exclusion + visibility | **Blocks** the thread; never hold across a suspend call |
| **`ConcurrentHashMap`, `CopyOnWriteArrayList`** | Thread-safe collections | Compound operations still need care |
| **`by lazy`** | Thread-safe initialization by default | `LazyThreadSafetyMode.SYNCHRONIZED` |

```kotlin
val mutex = Mutex()
var count = 0
suspend fun increment() = mutex.withLock { count++ }

val atomic = AtomicInteger()
atomic.incrementAndGet()

_state.update { it.copy(count = it.count + 1) }     // StateFlow, atomic
```

- **Deadlock avoidance:** acquire locks in a consistent order; avoid calling unknown code while holding a lock; prefer message passing (channels) and confinement over multiple locks.
- **Do not use `runBlocking` on the main thread**: it blocks the thread that the coroutine may need, causing deadlocks and ANRs.

## 13. Database and network concurrency

### Room

- DAO functions marked `suspend` are **main-safe**: Room runs them on its own query executor.
- DAO functions returning `Flow<T>` re-emit whenever the table changes.
- Non-suspend, non-Flow DAO calls on the main thread **throw** unless `allowMainThreadQueries()` is set (do not use it).
- Group multi-step changes in a `@Transaction` so they are atomic.

```kotlin
@Dao interface ItemDao {
    @Query("SELECT * FROM item") fun observeAll(): Flow<List<Item>>
    @Upsert suspend fun upsert(items: List<Item>)
    @Transaction suspend fun replaceAll(items: List<Item>) { clear(); upsert(items) }
    @Query("DELETE FROM item") suspend fun clear()
}
```

### Retrofit and OkHttp

- Retrofit `suspend` functions are **main-safe**: OkHttp performs the call on its own dispatcher.
- OkHttp limits concurrent requests (64 total, 5 per host by default).
- Cancelling the coroutine cancels the HTTP call.

### Offline-first pattern

- The **database is the single source of truth**. The UI observes `dao.observeAll()`; a separate `suspend fun refresh()` writes network results to the DB, which re-emits automatically.

## 14. Architecture patterns

- **Inject dispatchers** instead of hardcoding them, so tests can replace them.

```kotlin
class ItemRepo(
    private val dao: ItemDao,
    private val api: Api,
    private val io: CoroutineDispatcher = Dispatchers.IO,
) {
    suspend fun refresh() = withContext(io) { dao.upsert(api.fetchItems()) }
}
```

- **Layering:** UI (collects state, sends events) → ViewModel (`viewModelScope`, exposes `StateFlow`) → Repository (main-safe suspend functions and Flows) → data sources.
- **Unidirectional data flow:** state flows down, events flow up; avoid two-way mutation of shared state.
- **Application scope** for work that must outlive screens (injected, with `SupervisorJob`):

```kotlin
@Module @InstallIn(SingletonComponent::class)
object CoroutinesModule {
    @Provides @Singleton @ApplicationScope
    fun appScope(): CoroutineScope = CoroutineScope(SupervisorJob() + Dispatchers.Default)
}
```

- Use WorkManager (not an application scope) when the work must survive **process death**.

## 15. Testing concurrent code

- Use **`runTest`**: it runs on **virtual time**, so `delay` and `debounce` finish instantly.
- Replace `Dispatchers.Main` in unit tests with `Dispatchers.setMain(testDispatcher)` and reset after.
- Inject dispatchers into repositories and use a `TestDispatcher`.
- `StandardTestDispatcher` queues work until you advance (`advanceUntilIdle`, `advanceTimeBy`); `UnconfinedTestDispatcher` runs eagerly.
- `StateFlow` never completes: collect it in `backgroundScope`, or use **Turbine** (`flow.test { awaitItem() }`).

```kotlin
class MainDispatcherRule(
    private val dispatcher: TestDispatcher = StandardTestDispatcher()
) : TestWatcher() {
    override fun starting(description: Description) = Dispatchers.setMain(dispatcher)
    override fun finished(description: Description) = Dispatchers.resetMain()
}

class ProfileViewModelTest {
    @get:Rule val mainRule = MainDispatcherRule()

    @Test fun loadsProfile() = runTest {
        val vm = ProfileViewModel(FakeRepo())
        vm.load()
        advanceUntilIdle()
        assertEquals(UiState.Data(fakeProfile), vm.state.value)
    }
}
```

- WorkManager has `work-testing` (`TestListenableWorkerBuilder`, `WorkManagerTestInitHelper`) for testing workers and constraints.

## 16. Debugging and performance

- **StrictMode** (debug builds) flags disk and network access on the main thread and leaked resources.

```kotlin
if (BuildConfig.DEBUG) {
    StrictMode.setThreadPolicy(StrictMode.ThreadPolicy.Builder().detectAll().penaltyLog().build())
    StrictMode.setVmPolicy(StrictMode.VmPolicy.Builder().detectLeakedClosableObjects().penaltyLog().build())
}
```

- **Android Studio Profiler (CPU)** and **Perfetto / system trace** show what the main thread is doing and which threads block.
- **ANR analysis:** read `traces.txt` or Play Console ANR clusters; look for the main thread's stack (blocked on a lock, I/O or `runBlocking`).
- **LeakCanary** detects leaked Activities and Fragments caused by long-lived background references.
- **Coroutine debugging:** name coroutines (`CoroutineName("sync")`), enable `-Dkotlinx.coroutines.debug`, use the Android Studio coroutine debugger.
- **Jank:** use the Jetpack Macrobenchmark and frame timing tools; keep main-thread work per frame small.
- **Baseline checks:** no I/O on main, no unbounded thread creation, no collection without a lifecycle.

## 17. Common pitfalls

- Blocking call inside `viewModelScope.launch` without `withContext(Dispatchers.IO)`.
- Using `GlobalScope`.
- `runBlocking` on the main thread (ANR or deadlock).
- Collecting flows without `repeatOnLifecycle` (work continues in the background).
- Two hot `collect` calls in the same coroutine (the second never runs).
- Mutating a list inside `StateFlow` and re-assigning it (no emission).
- Swallowing `CancellationException` with a broad `catch`.
- `try/catch` around `launch` instead of inside it.
- Holding `Activity` / `Context` / `View` in a `Handler`, thread or singleton (leak).
- Using coroutines for work that must survive process death.
- Launching coroutines directly in a composable body.
- Unbounded parallelism (1,000 `async` downloads at once).
- Doing blocking work on `Dispatchers.Default`, starving CPU tasks.
- Hardcoded dispatchers that make tests slow and flaky.

## 18. Best practices checklist

- [ ] Main thread does only UI work and short operations.
- [ ] Every `suspend` function is **main-safe** (switches dispatcher internally).
- [ ] Dispatchers are **injected**, not hardcoded.
- [ ] Work is launched in a **lifecycle-bound scope** (`viewModelScope`, `lifecycleScope`) and never in `GlobalScope`.
- [ ] Flows are collected with `repeatOnLifecycle` or `collectAsStateWithLifecycle`.
- [ ] UI state is an **immutable** class exposed as `StateFlow`; updates use `update { }`.
- [ ] One-time events use a `Channel`, not replayed state.
- [ ] `CancellationException` is rethrown; error handling is **inside** coroutines.
- [ ] Shared mutable state is confined, atomic, or protected by `Mutex`.
- [ ] Concurrency is bounded (`Semaphore`, `limitedParallelism`, `flatMapMerge(concurrency)`).
- [ ] Guaranteed work uses **WorkManager**; user-visible long work uses a **foreground service**.
- [ ] Tests use `runTest`, `setMain` and injected test dispatchers.
- [ ] StrictMode is on in debug builds; leaks are checked with LeakCanary.

## 19. 20 scenario-based interview questions

### Q1. The app freezes (ANR) when opening a screen

> **Scenario.** `onCreate` loads 10,000 rows from a database and parses JSON. On low-end phones the app freezes and sometimes shows an ANR.

**Answer**
- The work runs on the **main thread**, blocking input and drawing.
- Move it to a background dispatcher and expose the result as state.
- Use `Dispatchers.IO` for the DB, `Dispatchers.Default` for CPU parsing.

```kotlin
viewModelScope.launch {
    val rows = withContext(Dispatchers.IO) { dao.loadAll() }
    val parsed = withContext(Dispatchers.Default) { rows.map(::parse) }
    _state.value = UiState.Data(parsed)
}
```

*Follow-up: How would you find which call blocks main? (StrictMode and a CPU / system trace.)*

### Q2. `CalledFromWrongThreadException`

> **Scenario.** A callback from a network library updates a `TextView` and the app crashes.

**Answer**
- The callback runs on a **background thread**; only the main thread may touch views.
- Hop back with `runOnUiThread`, `view.post`, `Handler(Looper.getMainLooper())`, or `withContext(Dispatchers.Main)`.
- Better: expose the result as `StateFlow` and update views from a collector on the main thread.

*Follow-up: Does `viewModelScope.launch` run on main? (Yes, `Dispatchers.Main.immediate`.)*

### Q3. Rotation restarts a download

> **Scenario.** The user rotates the phone and the request restarts or the result is lost.

**Answer**
- The Activity is recreated, so work in `lifecycleScope` is cancelled.
- Run it in **`viewModelScope`** (the ViewModel survives configuration changes) and expose `StateFlow`.
- The recreated UI re-collects the latest state.

*Follow-up: Does viewModelScope survive process death? (No; use `SavedStateHandle` or WorkManager.)*

### Q4. Memory leak from a background thread

> **Scenario.** LeakCanary reports a leaked `Activity` held by an anonymous `Runnable` posted with a `Handler`.

**Answer**
- The anonymous inner class holds an implicit reference to the Activity; the queued message or running thread keeps it alive after `onDestroy`.
- Fixes: use lifecycle-aware coroutines; remove callbacks in `onDestroy` (`handler.removeCallbacksAndMessages(null)`); use a static class with a `WeakReference`; never store `Context` in long-lived objects.

*Follow-up: Why are coroutines in `viewModelScope` safe? (They cancel when the ViewModel clears and hold no Activity reference.)*

### Q5. Upload must finish even if the user closes the app

> **Scenario.** The user taps "Send report" then swipes the app away; the upload must still complete, with retries when offline.

**Answer**
- Coroutines and threads die with the process. Use **WorkManager** with a network constraint and exponential backoff.
- Use unique work to prevent duplicates.

```kotlin
val work = OneTimeWorkRequestBuilder<UploadWorker>()
    .setConstraints(Constraints.Builder().setRequiredNetworkType(NetworkType.CONNECTED).build())
    .setBackoffCriteria(BackoffPolicy.EXPONENTIAL, 30, TimeUnit.SECONDS)
    .build()
WorkManager.getInstance(ctx).enqueueUniqueWork("upload-$id", ExistingWorkPolicy.KEEP, work)
```

*Follow-up: When would an application scope be enough? (Short work that only needs to outlive the screen, not the process.)*

### Q6. Parallel API calls where one may fail

> **Scenario.** A home screen loads banners, recommendations and notifications. If notifications fail, the other two should still show.

**Answer**
- In `coroutineScope` one failing `async` cancels siblings. Use **`supervisorScope`** and handle each call.
- Rethrow `CancellationException` in your helper.

```kotlin
suspend fun <T> safe(block: suspend () -> T): T? =
    try { block() } catch (e: CancellationException) { throw e } catch (e: Exception) { null }

suspend fun loadHome() = supervisorScope {
    val b = async { safe { api.banners() } }
    val r = async { safe { api.recommendations() } }
    val n = async { safe { api.notifications() } }
    Home(b.await(), r.await(), n.await())
}
```

*Follow-up: Why not `runCatching`? (It also catches `CancellationException`.)*

### Q7. Wrong totals from a shared counter or cache

> **Scenario.** Several coroutines update the same `var total` and a `HashMap` cache; totals are off and sometimes a `ConcurrentModificationException` occurs.

**Answer**
- Race condition: `total += x` is read-modify-write, and `HashMap` is not thread-safe.
- Use `Mutex`, `AtomicInteger`, a `ConcurrentHashMap`, confinement to a single-thread dispatcher, or `MutableStateFlow.update { }`.
- Prefer immutable data and replacing the reference.

*Follow-up: Why not `synchronized` around a suspend call? (It blocks the thread and can deadlock; use `Mutex`.)*

### Q8. Search box fires too many requests and shows stale results

> **Scenario.** Every keystroke triggers a request and slow old responses overwrite new ones.

**Answer**
- Use `debounce`, `distinctUntilChanged` and **`flatMapLatest`**, which cancels the stale request.
- Put `catch` inside `flatMapLatest` so one failure does not end the stream.

```kotlin
val results = query
    .debounce(300)
    .distinctUntilChanged()
    .flatMapLatest { q -> repo.search(q).catch { emit(emptyList()) } }
    .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), emptyList())
```

*Follow-up: debounce versus sample? (debounce waits for silence; sample emits the latest per period.)*

### Q9. Location updates keep draining battery in the background

> **Scenario.** A fragment uses `lifecycleScope.launch { locationFlow.collect { } }`; GPS stays on when the app is backgrounded.

**Answer**
- `lifecycleScope` is cancelled only on **destroy**. Use **`repeatOnLifecycle(STARTED)`** so collection stops when the UI is not visible.
- In the ViewModel use `stateIn(..., WhileSubscribed(5_000))` so the upstream also stops.
- Use a foreground service only if tracking must continue in the background.

*Follow-up: Why 5 seconds? (It survives rotation without restarting the upstream.)*

### Q10. Long work in a BroadcastReceiver

> **Scenario.** A receiver for a system broadcast syncs data and is killed halfway.

**Answer**
- `onReceive` runs on the **main thread** and the process can be killed soon after it returns.
- For short work use `goAsync()` and finish within the time limit (about 10 seconds).
- For anything longer or that must complete, **enqueue WorkManager** from `onReceive`.

*Follow-up: Can you start a plain background service from a receiver on modern Android? (Background start limits usually prevent it.)*

### Q11. "Sync every 5 minutes" requirement

> **Scenario.** Product wants data refreshed every 5 minutes, even in the background.

**Answer**
- `PeriodicWorkRequest` has a **15-minute minimum** and is deferrable (Doze can delay it).
- While the app is visible, poll with a coroutine loop (`while (true) { refresh(); delay(5 * 60_000) }`) scoped to `repeatOnLifecycle`.
- For truly real-time updates, use **push (FCM)** instead of polling; exact alarms and foreground services are restricted and battery-costly.

*Follow-up: What is Doze? (An idle-device mode that defers jobs, alarms and network.)*

### Q12. List scrolls with jank while images are processed

> **Scenario.** A `RecyclerView` decodes and resizes bitmaps in `onBindViewHolder`; scrolling stutters.

**Answer**
- Decoding on the main thread breaks the frame budget.
- Use an image library (Coil, Glide) that decodes on background threads, caches and cancels requests for recycled views.
- Custom CPU work goes to `Dispatchers.Default`, results cached, and cancelled when the view is recycled.

*Follow-up: What do you do when a ViewHolder is recycled mid-load? (Cancel its job / request.)*

### Q13. "Cannot access database on the main thread"

> **Scenario.** Room throws `IllegalStateException` when a DAO method is called from an Activity.

**Answer**
- Room forbids blocking queries on main. Make DAO methods **`suspend`** (main-safe) or return **`Flow`**.
- `allowMainThreadQueries()` only hides the problem and causes jank.

*Follow-up: Does a Flow-returning DAO method need `flowOn`? (No, Room runs queries on its own executor.)*

### Q14. `runBlocking` on the main thread freezes the app

> **Scenario.** A developer calls `runBlocking { repo.load() }` in `onCreate` "to keep it simple" and the screen hangs; sometimes the coroutine never finishes.

**Answer**
- `runBlocking` **blocks the main thread** until done, causing jank or ANR.
- If the coroutine needs `Dispatchers.Main`, it waits for the very thread that is blocked: **deadlock**.
- Replace it with `lifecycleScope` / `viewModelScope.launch` and render state when ready.

*Follow-up: Where is `runBlocking` acceptable? (`main()` functions and tests.)*

### Q15. One-time events replay after rotation

> **Scenario.** "Navigate to Home" sent via `StateFlow` fires again after rotation.

**Answer**
- `StateFlow` replays its latest value. Use a **`Channel`** exposed with `receiveAsFlow()` so each event is consumed once.
- Or store the event in state and clear it when handled.

```kotlin
private val _events = Channel<UiEvent>(Channel.BUFFERED)
val events = _events.receiveAsFlow()
fun onSaved() { viewModelScope.launch { _events.send(UiEvent.NavigateHome) } }
```

*Follow-up: Why not a SharedFlow with no replay? (Events are dropped when nobody collects, for example mid-rotation.)*

### Q16. Login, then profile, then orders

> **Scenario.** Each call needs the previous result. Someone suggests wrapping all three in `async`.

**Answer**
- Dependent calls must be **sequential**; plain suspend calls run in order without blocking the thread.
- Parallelize only independent parts (for example, profile and settings once the token exists).
- A failure stops the later steps automatically.

*Follow-up: Total time? (t_login + max(t_profile, t_settings) + t_orders.)*

### Q17. Work continues after the user leaves

> **Scenario.** Image processing continues running after the screen closes and the phone heats up.

**Answer**
- Cancellation is **cooperative**; a tight loop never checks it.
- Use `ensureActive()` or `yield()` in loops and `withContext(Dispatchers.Default)` for CPU work.
- Keep the work in `viewModelScope` so it is cancelled when the ViewModel clears.

```kotlin
withContext(Dispatchers.Default) {
    for (i in pixels.indices) {
        if (i % 1024 == 0) ensureActive()
        pixels[i] = transform(pixels[i])
    }
}
```

*Follow-up: Why must `CancellationException` be rethrown? (Swallowing it keeps the work alive.)*

### Q18. Whole app slows down under many blocking calls

> **Scenario.** 200 blocking file / JDBC-style calls run on `Dispatchers.Default`; CPU-bound tasks elsewhere become slow.

**Answer**
- `Default` has about as many threads as cores; blocking calls **starve CPU work**.
- Run blocking work on `Dispatchers.IO`, and cap parallelism with `Dispatchers.IO.limitedParallelism(n)` or a `Semaphore`.

*Follow-up: Why does IO not hurt Default? (They share a pool but blocking tasks are accounted separately.)*

### Q19. ViewModel tests are slow or crash on `Dispatchers.Main`

> **Scenario.** Unit tests fail with "Module with the Main dispatcher had failed to initialize" and a test with `delay(5000)` takes 5 seconds.

**Answer**
- Replace main with **`Dispatchers.setMain(testDispatcher)`** and reset after.
- Use **`runTest`** (virtual time) and `advanceUntilIdle()`.
- Inject dispatchers into repositories.

*Follow-up: StandardTestDispatcher versus UnconfinedTestDispatcher? (Queued and controlled versus eager.)*

### Q20. A coroutine launched inside a composable runs repeatedly

> **Scenario.** A developer writes `scope.launch { vm.load() }` directly in a composable body and the request fires on every recomposition.

**Answer**
- The composable body can re-run many times; side effects there are repeated.
- Use **`LaunchedEffect(key)`** to run once per key, or call `vm.load()` from the ViewModel's `init` / an event handler.
- Launch from click handlers with `rememberCoroutineScope()`.

```kotlin
LaunchedEffect(userId) { vm.load(userId) }        // runs once per userId
Button(onClick = { scope.launch { vm.refresh() } }) { Text("Refresh") }
```

*Follow-up: What does `rememberUpdatedState` solve? (Using the latest lambda inside a long-running effect without restarting it.)*

## 20. Appendix: quick-fire questions and cheat sheet

### 15 quick-fire questions

| Question | Short answer |
|---|---|
| 1. Why not do work on the main thread? | It draws the UI and handles input; blocking it causes jank and ANRs. |
| 2. Concurrency vs parallelism? | In progress together vs literally running at the same time. |
| 3. What is a Looper? | A loop on a thread that runs messages from its MessageQueue; Handlers post to it. |
| 4. Why was AsyncTask deprecated? | Leaks, lifecycle problems, inconsistent behaviour; coroutines and WorkManager replace it. |
| 5. Suspend vs blocking? | Suspending frees the thread; blocking holds it. |
| 6. Which dispatcher for what? | Main for UI, IO for blocking I/O, Default for CPU work. |
| 7. What is main-safety? | A suspend function that is safe to call from the main thread because it switches dispatcher internally. |
| 8. viewModelScope vs lifecycleScope? | ViewModel lifetime (survives rotation) vs Activity / Fragment lifetime. |
| 9. Why avoid GlobalScope? | No lifecycle, work leaks and cannot be cancelled with the screen. |
| 10. repeatOnLifecycle purpose? | Starts collection when visible and cancels it when not, saving battery. |
| 11. StateFlow vs SharedFlow? | StateFlow always has a value and skips equal ones; SharedFlow has configurable replay and emits every value. |
| 12. When WorkManager? | Deferrable work that must complete even if the app closes, with constraints and retries. |
| 13. Foreground service vs WorkManager? | Foreground service for user-visible ongoing work; WorkManager for deferrable guaranteed work. |
| 14. Atomic vs volatile? | Atomic gives atomic operations; volatile gives visibility only. |
| 15. How to stop a data race? | Immutability, confinement, Mutex, atomics, or `StateFlow.update`. |

### Cheat sheet: which tool for which problem

| Problem | Tool |
|---|---|
| Heavy work off the main thread | `withContext(Dispatchers.IO / Default)` |
| UI state that survives rotation | `StateFlow` + `stateIn(WhileSubscribed(5_000))` |
| Collect safely in the UI | `repeatOnLifecycle(STARTED)` / `collectAsStateWithLifecycle()` |
| Parallel independent calls | `coroutineScope { async ... awaitAll() }` |
| Parallel with partial failure | `supervisorScope` + per-call try/catch |
| Dependent calls | Plain sequential suspend calls |
| Limit parallelism | `Semaphore`, `limitedParallelism(n)`, `flatMapMerge(concurrency)` |
| Protect shared state | `Mutex`, atomics, confinement, `StateFlow.update` |
| Search as you type | `debounce` + `distinctUntilChanged` + `flatMapLatest` |
| One-time UI events | `Channel` + `receiveAsFlow()` |
| Guaranteed background work | WorkManager |
| Long user-visible work | Foreground service |
| Short work that outlives a screen | Injected application scope with `SupervisorJob` |
| Bridge callbacks | `suspendCancellableCoroutine`, `callbackFlow` + `awaitClose` |
| Side effects in Compose | `LaunchedEffect`, `rememberCoroutineScope`, `DisposableEffect` |
| Test coroutines | `runTest`, `setMain`, injected dispatchers, Turbine |
| Find main-thread problems | StrictMode, Profiler, Perfetto, LeakCanary |

---

*Note: code snippets are illustrative; `api`, `repo`, `dao` and similar names stand in for your own classes. Some APIs (`debounce`, `flatMapLatest`) may need `@OptIn` annotations depending on your library versions, and platform limits (ANR timeouts, foreground service rules, exact alarm permissions) change between Android versions, so check the current Android documentation for your target SDK.*
