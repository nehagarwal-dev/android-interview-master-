# Kotlin Coroutines: Complete Guide + 20 Scenario-Based Interview Questions

A study guide covering coroutine fundamentals, dispatchers, scopes, structured concurrency, sequential and parallel calls, cancellation, exception handling, internals, and 20 scenario-based interview questions.

## Table of Contents

**Part 1: Complete Guide**
1. [What is a coroutine?](#1-what-is-a-coroutine)
2. [Why use them?](#2-why-use-them)
3. [Core building blocks](#3-core-building-blocks)
4. [Dispatchers](#4-dispatchers)
5. [Scopes](#5-scopes)
6. [Structured concurrency](#6-structured-concurrency)
7. [Sequential execution](#7-sequential-execution)
8. [Cancellation](#8-cancellation)
9. [Exception handling](#9-exception-handling)
10. [Context and Job](#10-context-and-job)
11. [Flow, StateFlow, SharedFlow, Channel](#11-flow-stateflow-sharedflow-channel)
12. [How coroutines work internally](#12-how-coroutines-work-internally)
13. [Best practices](#13-best-practices)

**Part 2: [20 Scenario-Based Interview Questions](#part-2-20-scenario-based-interview-questions)**

**Appendix:** [A: 15 quick-fire questions](#appendix-a-15-quick-fire-concept-questions) · [B: cheat sheet](#appendix-b-cheat-sheet-which-tool-for-which-problem)

---

# Part 1: Complete Guide

## 1. What is a coroutine?

- A **lightweight, suspendable unit of work**, like a "light thread" managed by Kotlin, not by the OS.
- You can launch **100,000+ coroutines** easily; the same number of threads would crash the process.
- Coroutines run **on top of threads**. One thread can run many coroutines over time.
- They let you write **asynchronous code in a sequential style**, with no callbacks.
- **Suspend is not block:** a suspended coroutine releases its thread so other work can use it.

## 2. Why use them?

- No callback hell; code reads top to bottom.
- Very cheap: a few hundred bytes per coroutine versus roughly 1 MB of stack for a thread.
- **Structured concurrency:** no leaked work, automatic cancellation, predictable lifetimes.
- Built-in cancellation and error propagation.
- Easy main-safety: switch threads with `withContext`.

## 3. Core building blocks

| Builder / API | Returns | Blocks the thread? | Use for |
|---|---|---|---|
| `launch { }` | `Job` | No | Fire-and-forget side effects |
| `async { }` | `Deferred<T>` | No (`await()` suspends) | Concurrent work that returns a value |
| `runBlocking { }` | `T` | **Yes** | `main()` and tests only |
| `withContext(d) { }` | `T` | No | Switch dispatcher and return a result |
| `coroutineScope { }` | `T` | No | Group children; fail together |
| `supervisorScope { }` | `T` | No | Group children; fail independently |
| `flow { }` / `produce { }` | Flow / Channel | No | Streams of values |

- **`suspend` function:** can pause and resume; callable only from a coroutine or another suspend function. It does **not** move work to a background thread by itself.
- **`Job`:** the lifecycle handle (`cancel()`, `join()`, `isActive`). **`Deferred<T>`** is a `Job` with a result.
- **`CoroutineContext`:** a set of elements: `Job`, dispatcher, `CoroutineName`, exception handler.
- **`CoroutineScope`:** defines the lifetime of every coroutine launched inside it.

## 4. Dispatchers

Dispatchers decide which thread runs the code.

| Dispatcher | Threads | Use for |
|---|---|---|
| `Dispatchers.Main` | Single UI thread (Android / Swing / JavaFX) | UI updates, light work |
| `Dispatchers.Main.immediate` | UI thread; runs immediately if already on it | Avoids a needless re-dispatch |
| `Dispatchers.IO` | Shared pool, default max **64 threads** (or core count if higher) | Network, disk, DB, any blocking call |
| `Dispatchers.Default` | Pool sized to **CPU cores (minimum 2)** | CPU-heavy work: sorting, parsing, image processing |
| `Dispatchers.Unconfined` | Starts in the caller thread, resumes wherever the resumer runs | Rare; some tests |
| `newSingleThreadContext(name)` | One dedicated thread (must be closed) | Thread-confined state |
| `Executor.asCoroutineDispatcher()` | Your own pool | Custom needs |
| `limitedParallelism(n)` | A view over an existing dispatcher | Cap concurrency without new threads |

- `IO` and `Default` **share one underlying pool** (`CoroutineScheduler`), so switching between them often does not change the thread at all.
- Use `Dispatchers.IO.limitedParallelism(n)` to cap work, for example to match a DB connection pool.
- Rule of thumb: **`Default` for CPU work, `IO` for blocking work, `Main` for UI.**

## 5. Scopes

| Scope | Lifetime | Notes |
|---|---|---|
| `GlobalScope` | Whole process | No parent, easy to leak work. **Avoid.** |
| `CoroutineScope(context)` | Until you cancel it | Your own scope; you own cancellation |
| `viewModelScope` (Android) | Until `onCleared()` | `Dispatchers.Main.immediate` + `SupervisorJob` |
| `lifecycleScope` (Android) | Activity / Fragment lifecycle | Pair with `repeatOnLifecycle(STARTED)` |
| `rememberCoroutineScope()` (Compose) | The composition | For event handlers in Compose |
| `coroutineScope { }` | Until all children finish | One child fails: siblings cancelled, exception rethrown |
| `supervisorScope { }` | Until all children finish | A child failure does **not** cancel siblings |
| `runBlocking` | Until the block completes | Bridges blocking and suspending code; blocks the thread |

## 6. Structured concurrency

- Every coroutine has a **parent**; parents and children form a tree.
- **A parent waits for all its children** before it completes.
- **Cancelling a parent cancels all of its children.**
- **A failing child cancels its parent**, which cancels the other children. A `SupervisorJob` stops this upward propagation.
- Result: no leaked work and predictable lifetimes.

## 7. Sequential execution

### 7.1 The default is sequential

- **Code inside a coroutine runs top to bottom.** Each suspend call finishes before the next one starts, even though the thread is free while waiting.
- Use it when call B **depends on the result of call A**.
- Total time = t1 + t2 + t3. The thread is not blocked, so other coroutines keep running.

```kotlin
suspend fun loadProfile(): Profile {
    val token = authApi.login()            // 1. wait for it
    val user  = userApi.getUser(token)     // 2. needs the token
    val posts = postApi.getPosts(user.id)  // 3. needs the user
    return Profile(user, posts)
}
```

### 7.2 Sequential versus parallel

```kotlin
// SEQUENTIAL: about 2 seconds
suspend fun sequential() {
    val a = fetchA()   // 1 s
    val b = fetchB()   // 1 s
}

// PARALLEL: about 1 second
suspend fun parallel() = coroutineScope {
    val a = async { fetchA() }
    val b = async { fetchB() }
    a.await() + b.await()
}
```

### 7.3 The trap: accidentally sequential `async`

```kotlin
// Looks parallel, but is SEQUENTIAL (await() suspends before B even starts)
val a = async { fetchA() }.await()
val b = async { fetchB() }.await()

// Correct: start everything first, then await
val a = async { fetchA() }
val b = async { fetchB() }
val result = a.await() + b.await()
```

**Rule:** call `await()` only after every `async` has been started.

### 7.4 Ways to enforce order

- **Plain suspend calls** in one coroutine: the simplest option.
- **`launch` + `join()`:** `val j = launch { one() }; j.join(); launch { two() }`.
- **`withContext`** is sequential by nature and also switches thread: read on `IO`, then parse on `Default`.
- **`async(start = CoroutineStart.LAZY)`** starts only on `start()` or `await()`, giving you manual control.
- **A `for` loop** runs one item at a time; `map { async { } }.awaitAll()` runs them concurrently.
- **`flatMapConcat`** (Flow) handles inner flows one after another; `flatMapMerge` runs them concurrently.
- **`Dispatchers.IO.limitedParallelism(1)`** or a **`Mutex`** serializes access to shared state.
- **A `Channel` with a single consumer** processes items strictly in arrival order (queue pattern).

```kotlin
val data   = withContext(Dispatchers.IO) { readFile() }       // step 1
val parsed = withContext(Dispatchers.Default) { parse(data) } // step 2, after step 1
```

### 7.5 Sequential with error handling

```kotlin
suspend fun checkout() {
    try {
        val order   = createOrder()   // if this fails, later steps never run
        val payment = pay(order)
        confirm(payment)
    } catch (e: CancellationException) {
        throw e                       // never swallow cancellation
    } catch (e: Exception) {
        rollback()
    }
}
```

| Approach | Total time | Pick it when |
|---|---|---|
| Sequential suspend calls | t1 + t2 + t3 | Each call needs the previous result |
| `async` + `awaitAll()` | about max(t1, t2, t3) | Calls are independent |
| `supervisorScope` + `async` | about max(t1, t2, t3) | Independent and one failure must not kill the rest |
| `Semaphore(n)` + `async` | between the two | Independent but concurrency must be capped |

## 8. Cancellation

- Cancellation is **cooperative**: the coroutine must suspend or check.
- Cancellable points: `delay()`, `yield()`, `withContext`, `await()` and every suspend function in kotlinx.coroutines.
- In tight CPU loops call `isActive`, `ensureActive()` or `yield()` yourself.
- Cancellation throws **`CancellationException`**. Never swallow it with a bare `catch (e: Exception)`; rethrow it.
- Cleanup goes in `finally`. To suspend inside cleanup use `withContext(NonCancellable) { }`.
- `withTimeout(ms)` throws `TimeoutCancellationException`; `withTimeoutOrNull(ms)` returns `null` instead.

## 9. Exception handling

| Builder | Where the exception goes | Gotcha |
|---|---|---|
| `launch` | Immediately to the parent (root: to `CoroutineExceptionHandler`) | A `try/catch` around `launch { }` does **not** catch it |
| `async` | Held until `await()`, then thrown there | A root `async` needs `try/catch` around `await()` |
| `supervisorScope` child | Handled by that child only | Siblings and parent keep running |

- `CoroutineExceptionHandler` works only on **root** coroutines (or direct children of a supervisor). It is a last-resort logger, not a recovery tool.
- Put `try/catch` **inside** the coroutine body where you can actually recover.

## 10. Context and Job

- Context elements combine with `+`: `Dispatchers.IO + CoroutineName("sync") + SupervisorJob()`.
- A child **inherits the parent context** but always gets a **new Job** (a child of the parent Job).
- A dispatcher passed to the builder overrides the inherited one.
- `Job` states: **New → Active → Completing → Completed**, or **Cancelling → Cancelled**.

## 11. Flow, StateFlow, SharedFlow, Channel

| Type | Hot or cold | Behaviour | Typical use |
|---|---|---|---|
| `Flow` | Cold | Runs per collector, only when collected; `flowOn` changes upstream dispatcher | Data pipelines, DB streams |
| `StateFlow` | Hot | Always has a value; replays latest; conflates equal values | UI state |
| `SharedFlow` | Hot | Configurable replay and buffer; many collectors | Broadcast events |
| `Channel` | Hot | Queue; each item goes to **one** receiver; send / receive suspend | Work queues, one-time events |
| `Mutex` / `Semaphore` | n/a | Non-blocking mutual exclusion / permit counting | Shared state, rate limiting |

See the separate Flow guide for details.

## 12. How coroutines work internally

### a) Suspend functions become state machines (CPS transform)

- The compiler adds a hidden **`Continuation`** parameter and changes the return type to `Any?`.
- The function returns either the real result **or** the marker `COROUTINE_SUSPENDED`.
- `Continuation<T>` is essentially a callback with `resumeWith(Result<T>)` and a `context`.
- The body is split at every **suspension point** into numbered **states** (`when (label)`).
- Local variables are saved in **fields of the continuation object** (on the heap). That is how a coroutine "remembers" where it stopped.
- One continuation object is allocated per suspend call chain and reused across its suspension points.

```kotlin
// You write
suspend fun getUser(): User

// Compiler produces (conceptually)
fun getUser(cont: Continuation<User>): Any?   // User  OR  COROUTINE_SUSPENDED
```

```kotlin
// Conceptual shape of: suspend fun work() { val a = fetchA(); val b = fetchB(a); use(b) }
fun work(cont: Continuation<Unit>): Any? {
    val sm = cont as? WorkSM ?: WorkSM(cont)  // reuse the state holder when resumed
    when (sm.label) {
        0 -> { sm.label = 1                   // START
               val r = fetchA(sm)             // pass the state machine as continuation
               if (r == COROUTINE_SUSPENDED) return r   // free the thread
               sm.a = r }                     // finished at once: keep going
        1 -> sm.a = sm.result                 // RESUMED after fetchA
    }
    // label 2 handles fetchB(sm.a) the same way, then runs use(b)
}
```

### b) Suspending

- The function calls another suspend function and passes its own continuation.
- If that function has to wait, it returns **`COROUTINE_SUSPENDED`**.
- The caller stores its `label` and locals, then **returns immediately**. The **thread is free** for other work.

### c) Resuming

- When the result is ready (timer fired, network replied), someone calls `continuation.resumeWith(result)`.
- The continuation is wrapped in a **`DispatchedContinuation`**, which asks the **dispatcher** to run it.
- The dispatcher schedules it on one of its threads and `invokeSuspend()` runs.
- The state machine jumps to the saved `label` and continues.

### d) Dispatcher internals

- A dispatcher is a `CoroutineDispatcher` (`dispatch(context, block)`) and also a `ContinuationInterceptor`, so it wraps every continuation to control **where it resumes**.
- `Default` and `IO` use **`CoroutineScheduler`**: worker threads with **local queues** plus a **global queue**.
- **Work stealing:** idle workers take tasks from busy ones.
- CPU-bound and blocking tasks are accounted separately, which is why `IO` can grow past the core count without starving `Default`.
- `Dispatchers.Main` posts to the main `Handler` / `Looper` on Android.

### e) Job tree internals

- Each coroutine is an `AbstractCoroutine`, which is both a **`Job` and a `Continuation`**.
- Launching a child **registers it with the parent Job** (the parent keeps a list of children).
- On cancel or failure the Job notifies children and parent through completion handlers. That is how structured concurrency propagates.

### f) Why it is cheap

- No OS thread per coroutine: just **a heap object (continuation) plus a Job**, roughly 100 to a few hundred bytes.
- A "context switch" is a method return and call, not a kernel thread switch.

## 13. Best practices

- Never use `GlobalScope`; use `viewModelScope`, `lifecycleScope` or a scope you own and cancel.
- **Inject dispatchers** instead of hardcoding them (testability).
- Make suspend functions **main-safe**: use `withContext(Dispatchers.IO)` inside them.
- Do not use `runBlocking` on the UI thread or in production paths.
- Never swallow `CancellationException`.
- Use `coroutineScope { async { }; async { } }` for parallel decomposition.
- Test with `runTest` and `StandardTestDispatcher`.
- Collect flows in Android UI with `repeatOnLifecycle` or `collectAsStateWithLifecycle`.

```kotlin
suspend fun loadScreen(): Screen = coroutineScope {
    val user = async(Dispatchers.IO) { api.getUser() }
    val feed = async(Dispatchers.IO) { api.getFeed() }
    Screen(user.await(), feed.await())   // parallel, structured, auto-cancelled on failure
}
```

---

# Part 2: 20 Scenario-Based Interview Questions

Each question gives a realistic situation, then the reasoning and the fix an interviewer expects to hear.

## Q1. The screen freezes after calling an API inside a coroutine

> **Scenario.** A developer writes `viewModelScope.launch { val r = httpClient.execute(request) }` and the UI stutters or shows an ANR. "But it is a coroutine, so it is async!" Explain what is wrong.

**Answer**

- `viewModelScope` runs on `Dispatchers.Main.immediate`, so the **blocking** `execute()` runs on the UI thread.
- **`launch` does not move work off the thread.** Only a dispatcher change or a truly suspending call does.
- Fix: make the repository **main-safe** with `withContext(Dispatchers.IO)`, or use a library whose call is genuinely suspending (Retrofit `suspend` functions, Ktor).

```kotlin
// BAD: blocking call on Main
viewModelScope.launch { val r = httpClient.execute(request) }

// GOOD: main-safe suspend function, callers need not know about threads
suspend fun fetch(): Response = withContext(Dispatchers.IO) { httpClient.execute(request) }
viewModelScope.launch { val r = repo.fetch() }
```

*Follow-up: What does suspend actually mean for the thread? (It is released only at a real suspension point.)*

## Q2. Three independent API calls on one screen; one fails

> **Scenario.** A home screen loads banners, recommendations and notifications in parallel. When notifications fail, the whole screen currently shows an error, but the product owner wants the other two sections to still appear.

**Answer**

- In `coroutineScope`, one failing `async` **cancels its siblings** and rethrows, which is the behaviour you see.
- Use **`supervisorScope`** so each child fails independently, and handle errors per call.
- Do not use `runCatching` blindly: it also catches `CancellationException`. Rethrow it.

```kotlin
suspend fun <T> safe(block: suspend () -> T): T? =
    try { block() }
    catch (e: CancellationException) { throw e }
    catch (e: Exception) { null }

suspend fun loadHome(): Home = supervisorScope {
    val banners = async { safe { api.banners() } }
    val recs    = async { safe { api.recommendations() } }
    val notifs  = async { safe { api.notifications() } }
    Home(banners.await(), recs.await(), notifs.await())   // null = section hidden
}
```

*Follow-up: Why not just wrap the whole coroutineScope in try/catch? (You would lose the successful results.)*

## Q3. Login, then profile, then orders: each depends on the previous

> **Scenario.** You must call `login()`, use its token for `getProfile(token)`, then use the user id for `getOrders(id)`. Someone proposes running all three with `async` to save time. Is that right?

**Answer**

- No. The calls are **data-dependent**, so they cannot run in parallel. Plain sequential suspend calls are correct.
- Sequential code in a coroutine is still non-blocking: the thread is released during each wait.
- Any failure stops the later steps automatically because the exception propagates up.
- Parallelize only independent work (for example, profile and settings once the token exists).

```kotlin
suspend fun loadAccount(): Account {
    val token = auth.login()
    val (profile, settings) = coroutineScope {          // independent pair: parallel
        val p = async { api.getProfile(token) }
        val s = async { api.getSettings(token) }
        p.await() to s.await()
    }
    val orders = api.getOrders(profile.id)               // needs profile: sequential
    return Account(profile, settings, orders)
}
```

*Follow-up: Total time for this version versus fully sequential? (t_login + max(t_profile, t_settings) + t_orders.)*

## Q4. async is used but it is not any faster

> **Scenario.** A teammate wrote two `async` calls, but the screen takes the sum of both durations. Find the bug.

**Answer**

- `async { }.await()` **suspends immediately**, so the second `async` does not start until the first finishes. It is sequential in disguise.
- Start all `async` blocks first, then `await()` them (or use `awaitAll()`).

```kotlin
// Sequential (2 s)
val a = async { fetchA() }.await()
val b = async { fetchB() }.await()

// Parallel (1 s)
val da = async { fetchA() }
val db = async { fetchB() }
val result = da.await() to db.await()

// Many items
val all = ids.map { async { api.fetch(it) } }.awaitAll()
```

*Follow-up: Is `async { fetchA() }.await()` ever useful? (Yes: `withContext` is the cleaner way to switch dispatcher.)*

## Q5. try/catch around launch does not stop the crash

> **Scenario.** The app crashes with an unhandled exception even though the call site has a `try/catch` around `scope.launch`.

**Answer**

- `launch` returns immediately; the exception happens later inside the coroutine, so the outer `try/catch` has already exited. It never sees the exception.
- `launch` propagates failures **to the parent**; for a root coroutine they reach the `CoroutineExceptionHandler` or the thread's uncaught handler (crash).
- Fix: put `try/catch` **inside** the coroutine, or install a handler on the root `launch` as a last resort.
- For `async`, the exception is thrown at `await()`, so wrap `await()`.

```kotlin
// Does NOT catch
try { scope.launch { error("boom") } } catch (e: Exception) { }

// Catches
scope.launch { try { error("boom") } catch (e: Exception) { showError() } }

// Last-resort logging on a root coroutine
val handler = CoroutineExceptionHandler { _, e -> log(e) }
scope.launch(handler) { riskyWork() }
```

*Follow-up: Does a CoroutineExceptionHandler on a child launch work? (No, only on the root or under a supervisor.)*

## Q6. Search box: results arrive for old queries

> **Scenario.** Typing "kotlin" fires seven API calls. A slow response for "kot" arrives after the response for "kotlin" and overwrites the correct list. Design a fix.

**Answer**

- **Cancel the previous request** when a new one starts, and add a **debounce** to avoid unnecessary calls.
- With Flow: `debounce` + `distinctUntilChanged` + **`flatMapLatest`**, which cancels the inner flow for stale input.
- Without Flow: keep a `searchJob`, call `cancel()` before launching the next one.

```kotlin
@OptIn(ExperimentalCoroutinesApi::class)
val results: StateFlow<List<Item>> = query
    .debounce(300)
    .distinctUntilChanged()
    .flatMapLatest { q -> repo.search(q) }       // previous search is cancelled
    .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), emptyList())

// Job-based version
private var searchJob: Job? = null
fun onQueryChanged(q: String) {
    searchJob?.cancel()
    searchJob = viewModelScope.launch { delay(300); _state.value = repo.searchOnce(q) }
}
```

*Follow-up: Difference between collectLatest, flatMapLatest and mapLatest? (Each cancels the previous block or inner flow.)*

## Q7. Screen rotation cancels the network call

> **Scenario.** The user rotates the phone mid-download and the request restarts or the result is lost. Which scope and state holder should be used?

**Answer**

- Activities are recreated on rotation; a coroutine in `lifecycleScope` is **cancelled** with the Activity.
- Launch in **`viewModelScope`**: the ViewModel survives configuration changes and cancels only in `onCleared()`.
- Expose results through **`StateFlow`**; the recreated UI re-collects the latest value.
- For work that must outlive even the ViewModel (user leaves the screen), see Q10.

```kotlin
class DetailViewModel(private val repo: Repo) : ViewModel() {
    private val _state = MutableStateFlow<UiState>(UiState.Loading)
    val state: StateFlow<UiState> = _state

    init { viewModelScope.launch { _state.value = UiState.Data(repo.load()) } }
}
```

*Follow-up: Why is it safe to leak nothing with viewModelScope? (It is cancelled when the ViewModel is cleared.)*

## Q8. A cancelled coroutine keeps burning CPU

> **Scenario.** The user leaves the screen, the job is cancelled, but image processing keeps running and the phone gets warm.

**Answer**

- Cancellation is **cooperative**. A tight loop with no suspension point never notices it.
- Insert **`ensureActive()`** (throws if cancelled), check `isActive`, or call `yield()` periodically.
- Run CPU work on `Dispatchers.Default` so it does not hold the UI thread.

```kotlin
suspend fun process(pixels: IntArray) = withContext(Dispatchers.Default) {
    for (i in pixels.indices) {
        if (i % 1024 == 0) ensureActive()      // cheap periodic check
        pixels[i] = transform(pixels[i])
    }
}
```

*Follow-up: Which standard suspend functions check cancellation for you? (delay, yield, await, withContext ...)*

## Q9. withTimeout does not work and screens keep working after closing

> **Scenario.** A helper wraps network calls with `catch (e: Exception)` and logs. After adopting it, `withTimeout` and screen-close cancellation seem to be ignored.

**Answer**

- `CancellationException` (and its subclass `TimeoutCancellationException`) is an `Exception`. A broad catch **swallows it**, so the coroutine believes it is still alive and carries on.
- `runCatching { }` has the same problem.
- Fix: rethrow `CancellationException` first, or catch only specific exception types.

```kotlin
// BAD: swallows cancellation
try { api.call() } catch (e: Exception) { log(e) }

// GOOD
try { api.call() }
catch (e: CancellationException) { throw e }
catch (e: IOException) { log(e) }
```

*Follow-up: What about a `finally` block that needs to suspend? (Use `withContext(NonCancellable)`.)*

## Q10. An upload must finish even if the user leaves the screen

> **Scenario.** The user taps "Send" and immediately navigates back. The upload coroutine was in `viewModelScope` and got cancelled. How do you guarantee completion?

**Answer**

- **Option 1: application-level scope** that outlives screens: `CoroutineScope(SupervisorJob() + Dispatchers.Default)` owned by the Application or a DI singleton.
- **Option 2: `WorkManager`** when it must survive process death, retries and constraints (network, battery).
- For short cleanup after cancellation inside a coroutine use `try/finally` with **`withContext(NonCancellable)`**.
- Do not reach for `GlobalScope`; an owned application scope is the explicit, testable version of the same idea.

```kotlin
class AppScope { val scope = CoroutineScope(SupervisorJob() + Dispatchers.Default) }

class Uploader(private val app: AppScope, private val api: Api) {
    fun send(file: File) = app.scope.launch { api.upload(file) }   // survives screen exit
}

// Cleanup that must run even when cancelled
try { work() } finally { withContext(NonCancellable) { flushToDisk() } }
```

*Follow-up: Why SupervisorJob in the application scope? (One failed upload must not cancel every other task.)*

## Q11. 1,000 image downloads exhaust memory and hit rate limits

> **Scenario.** A gallery launches one `async` per image with `awaitAll()`. The device runs out of memory and the server returns HTTP 429.

**Answer**

- Coroutines are cheap, but **the resources they use are not**: sockets, bitmaps and server quotas.
- Cap concurrency with a **`Semaphore`**, `limitedParallelism(n)` or `flatMapMerge(concurrency = n)` on a Flow.
- Keep it structured so a failure cancels the remaining downloads.

```kotlin
suspend fun downloadAll(urls: List<String>) = coroutineScope {
    val gate = Semaphore(8)                      // at most 8 in flight
    urls.map { url ->
        async(Dispatchers.IO) { gate.withPermit { download(url) } }
    }.awaitAll()
}

// Flow alternative
urls.asFlow().flatMapMerge(concurrency = 8) { flow { emit(download(it)) } }.toList()
```

*Follow-up: Semaphore versus limitedParallelism? (Semaphore limits a section of code; limitedParallelism limits a dispatcher.)*

## Q12. A shared counter gives wrong totals

> **Scenario.** 100 coroutines each increment a shared `var counter` 1,000 times on `Dispatchers.Default`. The result is less than 100,000 and changes on every run.

**Answer**

- Classic **race condition**: `counter++` is read-modify-write and coroutines run on several threads.
- Options: **`Mutex`**, `AtomicInteger`, confine state to a **single-threaded dispatcher** (`limitedParallelism(1)`), or `MutableStateFlow.update { }`.
- Do **not** wrap a suspend call in `synchronized`; use `Mutex.withLock`, which suspends instead of blocking.

```kotlin
val mutex = Mutex()
var counter = 0
coroutineScope {
    repeat(100) {
        launch(Dispatchers.Default) { repeat(1000) { mutex.withLock { counter++ } } }
    }
}
// Simpler for a plain number:  val counter = AtomicInteger();  counter.incrementAndGet()
// For UI state:                state.update { it.copy(count = it.count + 1) }
```

*Follow-up: Is Mutex reentrant? (No. Locking twice from the same coroutine deadlocks.)*

## Q13. Retry with backoff, but never retry a cancelled call

> **Scenario.** Flaky network: retry up to 3 times with exponential backoff. When the user closes the screen, retrying must stop immediately.

**Answer**

- Retry only **expected, transient** exceptions (for example `IOException`), not everything.
- Use `delay()` for backoff: it is non-blocking **and cancellable**.
- Rethrow `CancellationException` so cancellation is never retried.

```kotlin
suspend fun <T> retry(times: Int = 3, first: Long = 500, block: suspend () -> T): T {
    var wait = first
    repeat(times - 1) {
        try { return block() }
        catch (e: CancellationException) { throw e }
        catch (e: IOException) { /* transient: fall through and retry */ }
        delay(wait)
        wait *= 2
    }
    return block()                               // last attempt: let the exception escape
}
```

*Follow-up: How would you do this with Flow? (Use the `retryWhen` or `retry` operators.)*

## Q14. Give up on a slow call after 5 seconds and show cached data

> **Scenario.** A pricing API is sometimes slow. After 5 seconds the app must show the last cached price instead of spinning.

**Answer**

- **`withTimeoutOrNull(5_000) { }`** returns `null` on timeout, so fallback logic is a simple elvis operator.
- `withTimeout` instead throws `TimeoutCancellationException` (a subclass of `CancellationException`) to the caller, so use it only when a timeout should be treated as an error.
- The inner call must be **cancellable** (suspending or checking `isActive`), otherwise the timeout cannot interrupt it.

```kotlin
val price = withTimeoutOrNull(5_000) { api.fetchPrice() } ?: cache.lastPrice()
```

*Follow-up: What if the inner code is a blocking JDBC call? (It will not be interrupted; run it with a cancellable wrapper.)*

## Q15. Unit-testing a ViewModel that uses delay and viewModelScope

> **Scenario.** Tests fail with "Module with the Main dispatcher had failed to initialize", and a test with `delay(5000)` would take five real seconds.

**Answer**

- There is no Android main looper in unit tests: replace it with **`Dispatchers.setMain(testDispatcher)`** and reset afterwards.
- Use **`runTest`**: it runs on **virtual time**, so `delay(5000)` completes instantly.
- **Inject dispatchers** into classes so tests can supply a `TestDispatcher`.
- Use `advanceUntilIdle()` or `advanceTimeBy()` to progress scheduled coroutines.

```kotlin
class VmTest {
    private val dispatcher = StandardTestDispatcher()
    @Before fun setUp() { Dispatchers.setMain(dispatcher) }
    @After  fun tearDown() { Dispatchers.resetMain() }

    @Test fun loadsData() = runTest(dispatcher) {
        val vm = ListViewModel(FakeRepo())
        vm.load()
        advanceUntilIdle()                       // skips virtual delays
        assertEquals(UiState.Data(listOf("a")), vm.state.value)
    }
}
```

*Follow-up: StandardTestDispatcher versus UnconfinedTestDispatcher? (Standard is queued and controlled; Unconfined runs eagerly.)*

## Q16. One-time navigation events are lost on rotation or fire twice

> **Scenario.** The ViewModel emits "navigate to Home" using `StateFlow`. After rotation the app navigates again; with a plain `SharedFlow` the event is sometimes missed.

**Answer**

- `StateFlow` **replays its latest value**, so a stale event is re-delivered.
- A `SharedFlow` without replay **drops** events when nobody is collecting (for example mid-rotation).
- Use a **`Channel`** exposed with `receiveAsFlow()`: events are buffered and each is consumed **once**.
- Alternative: model it as state (`navigateTo: Route?`) and have the UI call `onNavigated()` to clear it.

```kotlin
private val _events = Channel<UiEvent>(Channel.BUFFERED)
val events: Flow<UiEvent> = _events.receiveAsFlow()

fun onSaved() { viewModelScope.launch { _events.send(UiEvent.NavigateHome) } }
```

*Follow-up: What if two collectors read the channel? (Each event goes to only one of them.)*

## Q17. Wrapping a callback-based SDK (location, Firebase, Bluetooth)

> **Scenario.** A legacy SDK delivers results through callbacks and listeners. You want clean suspend functions and flows, without leaking listeners when the caller is cancelled.

**Answer**

- One-shot callback: **`suspendCancellableCoroutine`**. Resume **exactly once** and register `invokeOnCancellation` to cancel the underlying request.
- Continuous callbacks: **`callbackFlow`** with `trySend` and a mandatory **`awaitClose { }`** that unregisters the listener.
- Without `awaitClose` the flow throws; without cleanup the listener leaks.

```kotlin
suspend fun currentLocation(): Location = suspendCancellableCoroutine { cont ->
    val request = client.requestOnce(
        onSuccess = { cont.resume(it) },
        onError   = { cont.resumeWithException(it) })
    cont.invokeOnCancellation { request.cancel() }
}

fun locationUpdates(): Flow<Location> = callbackFlow {
    val listener = LocationListener { trySend(it) }
    client.register(listener)
    awaitClose { client.unregister(listener) }   // runs on cancel or close
}
```

*Follow-up: Why prefer suspendCancellableCoroutine over suspendCoroutine? (It supports cancellation and cleanup.)*

## Q18. Blocking database calls slow the whole app

> **Scenario.** A service runs 200 blocking JDBC queries concurrently on `Dispatchers.Default`. CPU-bound tasks elsewhere become sluggish, and the DB pool has only 10 connections.

**Answer**

- `Default` has only as many threads as CPU cores; **blocking calls starve CPU work**. Blocking work belongs on `Dispatchers.IO`.
- Even on `IO`, 200 parallel queries waiting for 10 connections just queue up. Create a **limited view**: `Dispatchers.IO.limitedParallelism(10)`.
- It reuses IO threads (no new pool) but allows at most 10 tasks at once, matching the connection pool.

```kotlin
val dbDispatcher = Dispatchers.IO.limitedParallelism(10)

suspend fun runQuery(sql: String) = withContext(dbDispatcher) { jdbc.execute(sql) }
```

*Follow-up: Why can IO have more threads than cores without hurting Default? (Blocking tasks are accounted separately.)*

## Q19. A function with coroutineScope never returns

> **Scenario.** A screen setup function launches a data load and a collector of an event stream inside `coroutineScope`. The function never completes and the UI spinner never disappears.

**Answer**

- **`coroutineScope` waits for all its children.** Collecting a `SharedFlow` or a channel that never completes never finishes, so the scope never returns.
- Fix: launch the infinite collector in a **longer-lived scope** (for example `viewModelScope`), or bound it with `take`, `first`, `takeWhile` or a cancel signal.
- Other common "stuck" causes: `runBlocking` on the thread it depends on (**deadlock**), waiting for a `CompletableDeferred` nobody completes, a `Channel` that is never closed.
- Debug with `CoroutineName`, the `-Dkotlinx.coroutines.debug` flag, and a thread dump or `DebugProbes`.

```kotlin
// Never returns: the second child never ends
suspend fun setup() = coroutineScope {
    launch { loadData() }
    launch { events.collect { handle(it) } }
}

// Fix: collect the endless stream in the owning scope
suspend fun setup() { loadData() }
init { viewModelScope.launch { events.collect { handle(it) } } }
```

*Follow-up: Does cancelling the collector coroutine end the SharedFlow? (No, it only stops that collector.)*

## Q20. Flow keeps collecting in the background and drains the battery

> **Scenario.** A fragment collects a location flow in `lifecycleScope.launch { flow.collect { } }`. When the app goes to the background GPS keeps running, and sometimes the UI is updated after the view is destroyed.

**Answer**

- `lifecycleScope` is cancelled only when the **lifecycle is destroyed**, not when the app is stopped.
- Use **`repeatOnLifecycle(STARTED)`**: it starts collection when the UI becomes visible and **cancels** it when it stops (or `collectAsStateWithLifecycle()` in Compose).
- In the ViewModel, convert cold flows with **`stateIn(..., WhileSubscribed(5_000))`** so the upstream stops 5 seconds after the last subscriber leaves but survives rotation.

```kotlin
// ViewModel
val state: StateFlow<UiState> = repo.observe()
    .map { UiState.Data(it) }
    .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), UiState.Loading)

// Fragment
viewLifecycleOwner.lifecycleScope.launch {
    viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
        vm.state.collect { render(it) }
    }
}
```

*Follow-up: Why 5 seconds in WhileSubscribed? (It bridges short gaps such as rotation without restarting the upstream.)*

---

# Appendix A: 15 Quick-Fire Concept Questions

| Question | Short answer |
|---|---|
| 1. Coroutine vs thread? | A coroutine is a lightweight suspendable computation managed by Kotlin; threads are heavy, OS-managed. Many coroutines share a few threads. |
| 2. Suspend vs blocking? | Blocking holds the thread; suspending pauses the coroutine and releases the thread. |
| 3. What does `suspend` do? | Marks a function that can pause. It adds a hidden `Continuation` parameter and becomes a state machine. It does not change threads. |
| 4. launch vs async? | `launch` returns a `Job` (fire-and-forget); `async` returns `Deferred<T>` and the result and exception arrive at `await()`. |
| 5. runBlocking vs coroutineScope vs withContext? | `runBlocking` blocks; `coroutineScope` suspends until children finish; `withContext` suspends, switches dispatcher and returns a value. |
| 6. Main, IO, Default, Unconfined? | UI thread; blocking work (64+ threads); CPU work (core count); caller thread then resumer thread (rare). |
| 7. Structured concurrency? | Parent-child tree: parent waits for children, cancel propagates down, failure propagates up unless supervised. |
| 8. coroutineScope vs supervisorScope? | First: a child failure cancels siblings. Second: children fail independently. |
| 9. Why avoid GlobalScope? | No parent and no lifecycle, so work leaks and cannot be cancelled with the screen. |
| 10. How does cancellation work? | Cooperative: suspend functions check; loops need `ensureActive()`. It throws `CancellationException`, which must not be swallowed. |
| 11. Exceptions in launch vs async? | `launch` propagates to the parent immediately; `async` holds it until `await()`. The handler works only on root coroutines. |
| 12. How do coroutines work internally? | CPS transform + state machine; `COROUTINE_SUSPENDED` frees the thread; `resumeWith` goes through the dispatcher to `invokeSuspend`. |
| 13. What does a child inherit from CoroutineContext? | Everything from the parent (dispatcher, name, handler) except the Job, which is a new child Job. |
| 14. Flow vs StateFlow vs SharedFlow vs Channel? | Cold stream; hot state with latest value; hot events with replay; hot queue where each item goes to one receiver. |
| 15. How to run in parallel and limit concurrency? | `coroutineScope { map { async { } }.awaitAll() }`; limit with `Semaphore`, `limitedParallelism` or `flatMapMerge(concurrency)`. |

# Appendix B: Cheat Sheet: Which Tool For Which Problem

| Problem | Tool |
|---|---|
| Dependent calls (B needs A) | Plain sequential suspend calls |
| Independent calls, all needed | `coroutineScope { async ... awaitAll() }` |
| Independent calls, partial failure is fine | `supervisorScope` + per-call try/catch |
| Switch thread / make function main-safe | `withContext(Dispatchers.IO)` or `Default` |
| Cap parallelism | `Semaphore`, `limitedParallelism(n)`, `flatMapMerge(concurrency)` |
| Protect shared mutable state | `Mutex`, atomics, single-thread dispatcher, `StateFlow.update` |
| Timeout with fallback | `withTimeoutOrNull` |
| Only the latest request matters | `debounce` + `flatMapLatest`, or cancel the previous `Job` |
| Bridge a callback API | `suspendCancellableCoroutine`, `callbackFlow` + `awaitClose` |
| One-time UI events | `Channel` + `receiveAsFlow()` |
| UI state that survives rotation | `StateFlow` + `stateIn(WhileSubscribed(5_000))` |
| Work that must outlive the screen | Application scope with `SupervisorJob`, or `WorkManager` |
| Cleanup after cancellation | `try/finally` + `withContext(NonCancellable)` |
| Testing | `runTest`, `Dispatchers.setMain`, injected dispatchers, `advanceUntilIdle` |

---

*Note: code snippets are illustrative; placeholder APIs such as `api`, `repo`, `client` and `jdbc` stand in for your own classes. Some operators (`debounce`, `flatMapLatest`) may require `@OptIn` annotations depending on your kotlinx.coroutines version.*
