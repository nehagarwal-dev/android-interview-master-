# Android Performance: Simple Lessons

Each lesson has: **the idea**, **bad vs good code**, **how to check**, and **one line to remember**.

Based on your reference repository, with extra lessons on network, battery, app size and build speed. Snippets show the idea and are not complete programs.

---

## Lesson 1: The main thread

**Idea:** the main thread is a single cashier. It draws the screen and handles touches. Give it a long job and everyone in the queue waits.

At 60 Hz it has about **16 ms** to produce each frame.

```kotlin
// Bad: network and database work blocks the screen
val user = runBlocking { repository.getUser() }

// Good: wait without blocking
viewModelScope.launch {
    _state.value = repository.getUser()   // repository switches to a background thread
}
```

```kotlin
suspend fun getUser(): User = withContext(Dispatchers.IO) { dao.readUser() }
```

| Work | Run on |
|---|---|
| Disk, network, database | `Dispatchers.IO` |
| Sorting, parsing, encryption | `Dispatchers.Default` |
| Updating the UI | `Dispatchers.Main` |

**Check:** enable StrictMode in debug builds.
**Remember:** the main thread is for UI only.

---

## Lesson 2: ANR (Application Not Responding)

**Idea:** if a touch is not handled within about **5 seconds**, Android can show "App isn't responding".

```kotlin
// Bad
button.setOnClickListener {
    val json = file.readText()
    show(Gson().fromJson(json, Report::class.java))
}

// Good
button.setOnClickListener {
    lifecycleScope.launch {
        val report = withContext(Dispatchers.IO) {
            Gson().fromJson(file.readText(), Report::class.java)
        }
        show(report)
    }
}
```

**Check:** Android Vitals, the ANR trace (look at the `"main"` thread) and `ApplicationExitInfo`.
**Remember:** find what the main thread was waiting for.

---

## Lesson 3: App startup

**Idea:** like opening a shop. Open the door first, then arrange the back room.

| Start type | Meaning |
|---|---|
| Cold | Process is created from nothing (slowest) |
| Warm | Process exists, Activity is recreated |
| Hot | Activity is brought to the front |

```kotlin
// Bad: everything starts before the first screen
override fun onCreate() {
    super.onCreate()
    analytics.init()
    ads.init()
    maps.init()
}

// Good: only essentials now, the rest later (if the SDK allows background init)
override fun onCreate() {
    super.onCreate()
    crashReporter.init()
    appScope.launch(Dispatchers.Default) { analytics.init() }
}
```

Also add a **Baseline Profile**, which lets Android pre-compile important code paths.

**Check:** Macrobenchmark `StartupTimingMetric`.
**Remember:** do only what the first screen needs.

---

## Lesson 4: Smooth UI with Views

**Idea:** a list reuses rows like a restaurant reuses plates. Preparing each plate must be quick.

```kotlin
// Bad: heavy work for every row
override fun onBindViewHolder(holder: Holder, position: Int) {
    val formatter = SimpleDateFormat("dd MMM", Locale.getDefault())
    holder.date.text = formatter.format(items[position].date)
}

// Good: the text was prepared earlier, off the main thread
override fun onBindViewHolder(holder: Holder, position: Int) {
    holder.date.text = getItem(position).dateLabel
}
```

Use `ListAdapter` with `DiffUtil`, keep layouts flat and never create objects in `onDraw`.

**Check:** Perfetto and Macrobenchmark `FrameTimingMetric`.
**Remember:** binding should only assign values.

---

## Lesson 5: Smooth UI with Compose

**Idea:** when state changes, Compose redraws the parts that read it. Read less, and read late.

```kotlin
// Bad: sorts on every recomposition
val sorted = users.sortedBy { it.name }

// Good: sorts only when users changes
val sorted = remember(users) { users.sortedBy { it.name } }
```

```kotlin
// Bad: recomposes on every scroll change
val showButton = listState.firstVisibleItemIndex > 0

// Good: recomposes only when true/false changes
val showButton by remember { derivedStateOf { listState.firstVisibleItemIndex > 0 } }
```

```kotlin
// Good: stable key for each row
LazyColumn { items(sorted, key = { it.id }) { UserRow(it) } }
```

**Check:** Layout Inspector recomposition counts, in addition to release-build benchmarks.
**Remember:** no heavy work inside a composable.

---

## Lesson 6: Memory leaks

**Idea:** you left a hotel but never returned the key, so the room cannot be used again. A leak keeps a closed screen in memory.

```kotlin
// Bad: singleton holds the Activity
object Tracker { var context: Context? = null }
Tracker.context = this

// Good
Tracker.context = applicationContext
```

```kotlin
// Bad: Fragment keeps its destroyed view
private lateinit var binding: FragmentHomeBinding

// Good
private var _binding: FragmentHomeBinding? = null
private val binding get() = _binding!!

override fun onDestroyView() {
    _binding = null
    super.onDestroyView()
}
```

```kotlin
// Good in Compose: whatever you register, remove
DisposableEffect(manager) {
    manager.addListener(listener)
    onDispose { manager.removeListener(listener) }
}
```

**Check:** LeakCanary and Android Studio Memory Profiler.
**Remember:** every "add" needs a "remove".

---

## Lesson 7: Images and memory use

**Idea:** do not carry a wall poster when you need a passport photo. A 4000 × 3000 image takes about **48 MB** in memory (4 bytes per pixel).

```kotlin
// Bad: full-size decode
imageView.setImageBitmap(BitmapFactory.decodeFile(path))

// Good: Coil loads in the background, sizes and caches
AsyncImage(
    model = url,
    contentDescription = "Product photo",
    modifier = Modifier.size(120.dp)
)
```

**Check:** Memory Profiler.
**Remember:** load images at the size you show.

---

## Lesson 8: Coroutines and threads

**Idea:** when the customer leaves, cancel the order.

```kotlin
// Bad: keeps running after the screen closes
GlobalScope.launch { loadData() }

// Good: cancelled with the ViewModel
viewModelScope.launch { loadData() }
```

```kotlin
// Good: long loops stop when cancelled
for (file in files) {
    ensureActive()
    process(file)
}
```

```kotlin
// Good: collect only while the screen is visible
val state by viewModel.state.collectAsStateWithLifecycle()
```

**Remember:** every coroutine needs an owner.

---

## Lesson 9: Storage and database

**Idea:** keep an index in your filing cabinet instead of opening every folder.

```kotlin
// Bad: writes on the calling thread
prefs.edit().putString("name", name).commit()

// Good: DataStore writes asynchronously
context.dataStore.edit { it[NAME] = name }
```

```kotlin
// Good: index the searched column and load only a page
@Entity(indices = [Index("accountId")])
data class Txn(@PrimaryKey val id: Long, val accountId: Long, val amount: Long)

@Query("SELECT * FROM Txn WHERE accountId = :id ORDER BY id DESC LIMIT 50")
suspend fun recent(id: Long): List<Txn>
```

**Check:** Database Inspector and StrictMode.
**Remember:** read only what you need, off the main thread.

---

## Lesson 10: Dependency injection cost

**Idea:** do not set out every tool in the workshop before you need one.

```kotlin
// Bad: built when the screen is injected
@Inject lateinit var pdfEngine: PdfEngine

// Better: built only on first use
@Inject lateinit var pdfEngine: dagger.Lazy<PdfEngine>

fun export() = lifecycleScope.launch(Dispatchers.Default) {
    pdfEngine.get().export()
}
```

This assumes `PdfEngine` is safe to create off the main thread.

**Remember:** `Lazy` delays the cost; the thread calling `get()` still pays it.

---

## Lesson 11: Background work and battery

**Idea:** post all letters in one trip, not one trip per letter.

```kotlin
// Good: runs when conditions are suitable
val request = OneTimeWorkRequestBuilder<UploadWorker>()
    .setConstraints(
        Constraints.Builder().setRequiredNetworkType(NetworkType.UNMETERED).build()
    )
    .build()
WorkManager.getInstance(context).enqueue(request)
```

Avoid frequent polling, long wake locks and unnecessary location updates.

**Check:** Background Task Inspector and Android Vitals.
**Remember:** deferrable work belongs in WorkManager.

---

## Lesson 12: Network

**Idea:** do not buy the same newspaper twice.

```kotlin
val client = OkHttpClient.Builder()
    .cache(Cache(File(context.cacheDir, "http"), 10L * 1024 * 1024))
    .connectTimeout(15, TimeUnit.SECONDS)
    .readTimeout(20, TimeUnit.SECONDS)
    .build()
```

Reuse one client, page large lists, compress data and retry with backoff. Do not cache sensitive banking responses on disk (use `Cache-Control: no-store`).

**Check:** Network Inspector.
**Remember:** fetch less, and reuse safely.

---

## Lesson 13: App size

**Idea:** pack only what you need for the trip.

```kotlin
buildTypes {
    release {
        isMinifyEnabled = true
        isShrinkResources = true
        proguardFiles(
            getDefaultProguardFile("proguard-android-optimize.txt"),
            "proguard-rules.pro"
        )
    }
}
```

Publish an **App Bundle**, use vector or WebP images and remove unused libraries. Test the release build after enabling R8.

**Check:** APK Analyzer.
**Remember:** smaller apps download and load faster.

---

## Lesson 14: Build speed (developer productivity)

```properties
# gradle.properties
org.gradle.caching=true
org.gradle.parallel=true
org.gradle.configuration-cache=true
```

Split into modules with clear boundaries and prefer KSP over kapt.

**Check:** `./gradlew assembleDebug --scan` or `--profile`.
**Remember:** measure the build before changing it.

---

## Lesson 15: How to solve any performance problem

1. **Reproduce** it on a low-end device with a release build.
2. **Measure** and note the number.
3. **Find** the cause with the right tool.
4. **Fix** one thing.
5. **Measure again.**
6. **Monitor** after release.

| Symptom | First tool |
|---|---|
| Slow start | Macrobenchmark, Perfetto |
| Janky scrolling | Perfetto, Layout Inspector |
| ANR | Android Vitals, ANR trace |
| Memory growth or crash | LeakCanary, Memory Profiler |
| Battery drain | Android Vitals, Background Task Inspector |
| Large download | APK Analyzer |

---

## Practice (try before reading the answers)

1. A screen freezes when you tap "Export". What do you check?
2. Memory grows each time you open and close a screen. Why?
3. A list stutters while scrolling. Name three checks.
4. Startup takes 4 seconds. What is your first step?

**Answers**
1. Work on the main thread; move file or CPU work to a background dispatcher.
2. Likely a leak: a listener, binding or context that is not released. Confirm with LeakCanary.
3. Heavy work during binding or composition, stable keys, and image sizes.
4. Measure a release cold start and trace it to find the slowest steps.

---

## 20 Scenario-Based Questions and Answers

Answer each one aloud before reading the answer.

### 1. The app shows "isn't responding" when a user taps "Download statement". What do you do?
Read the ANR trace and check the `main` thread. Move file and network work to `Dispatchers.IO`, show progress, and use WorkManager if the download must continue after the user leaves.

### 2. An ANR trace shows the main thread idle in `nativePollOnce`. Is that code the cause?
No. The thread was idle when the trace was taken. Check similar reports, logs, CPU load and device types for slow work that had already finished, many small tasks, or an external cause.

### 3. Cold start takes 4 seconds. How do you reduce it?
Measure a release build, then trace startup. Defer non-essential SDKs, remove heavy initializers, delay hidden UI and add a Baseline Profile. Measure again.

### 4. A push notification causes an ANR, but `onReceive` has only two lines.
The process was probably started cold, so `Application.onCreate`, providers and dependency setup used up the time. Make startup lighter for that path.

### 5. A `RecyclerView` stutters while scrolling.
Check `onBindViewHolder` for formatting, parsing or database calls. Prepare data earlier, use `ListAdapter`, flatten the row layout and load images at display size.

### 6. A Compose list recomposes far more than expected.
Check for new list instances, missing keys, unstable data and state read too high. Use `remember`, `derivedStateOf` and immutable models, then compare recomposition counts.

### 7. Memory rises each time a profile screen is opened and closed.
Suspect a leak. Run LeakCanary, follow the reference chain and look for an unremoved listener, a retained binding or a singleton holding the Activity.

### 8. A Fragment on the back stack keeps a large amount of memory.
Its view is destroyed but the Fragment is alive. Set the binding and view references to `null` in `onDestroyView` and collect with `viewLifecycleOwner`.

### 9. The app crashes with `OutOfMemoryError` in a photo gallery.
Decode images at the displayed size, use Coil or Glide with bounded caches, load pages lazily and do not hold bitmaps in a ViewModel or static list.

### 10. An API keeps polling after the user leaves the screen.
The coroutine outlives the screen. Use a lifecycle-aware scope with `repeatOnLifecycle`, or `stateIn` with `WhileSubscribed` and collect with `collectAsStateWithLifecycle()`.

### 11. The UI freezes although you used `viewModelScope.launch`.
`viewModelScope` starts on the main thread. Wrap blocking work in `withContext(Dispatchers.IO)` and CPU work in `withContext(Dispatchers.Default)`.

### 12. The main thread is `Blocked` waiting for a lock held by a logging thread.
Do not share a lock between main-thread code and slow I/O. Hand log entries to a queue or channel and let one background worker write them.

### 13. An ANR appears in `QueuedWork.waitToFinish`.
Pending `SharedPreferences.apply()` writes are being flushed. Reduce frequent writes or move to DataStore.

### 14. A screen takes a long time to open after adding Hilt dependencies.
Trace the injection. Remove heavy work from constructors and `@Provides` methods, and use `Lazy<T>` for objects not needed immediately. Call `get()` off the main thread if that object allows it.

### 15. A transaction screen with 50,000 records opens slowly.
Use Paging, add suitable database indexes, select only needed columns and format data off the main thread.

### 16. Users report battery drain from your app.
Check Android Vitals for wake locks and background work. Replace polling with push or WorkManager, batch uploads and stop location updates when they are not needed.

### 17. The app is smooth on your phone but slow for many users.
Check metrics by device model and RAM. Test a release build on a low-end phone, then reduce startup work, cache sizes, prefetching and heavy animation.

### 18. A new release doubles the ANR rate.
Pause or slow the rollout, compare clusters with the previous version and review changes to SDKs, startup, injection and feature flags. Disable the suspect feature remotely if possible.

### 19. Scrolling is fine in release but slow in debug. Should you optimise?
Judge performance on release builds, because debug builds add overhead. Optimise only if measurement on a representative device shows a problem.

### 20. As a lead, how do you stop performance problems from returning?
Set targets for startup, frames, ANR, crashes and memory. Add benchmarks and leak checks to CI, use a review checklist and monitor each rollout.
