# 1. Value proposition

Our value proposition is to centralize and simplify the academic life of university students on a single mobile platform, reducing wasted time and the mental load associated with scattered semester organization. With a built-in schedule builder that stores classrooms, days, and times in one place, a friend network that allows for instant comparison of free time, and a grade tracker with weighted averages and a "What Do I Need to Pass?" calculator that eliminates the errors of manual calculation, the app addresses the three main points of friction in student life.

By integrating schedule management, social coordination, and academic progress tracking into an intuitive experience with offline support for limited connectivity, Worqee empowers students to make faster, more informed decisions and focus on what truly matters: their academic performance.

The revenue model will be hybrid and scalable to maximize student adoption and capture institutional value: a freemium plan, with a basic schedule creator and limited schedule sharing with friends, that encourages word-of-mouth marketing; and a premium subscription for students with advanced features such as academic progress tracking, smart alerts, attendance history, unlimited schedule sharing with friends, and personal performance analytics.

In the initial phase, monetization will be direct to the user through affordable monthly or annual subscriptions and in-app purchases for specific features. We are not starting with partnerships with universities, study halls, or businesses. These institutional integrations would only be considered after validating traction, retention, and privacy. The strategy prioritizes organic growth, freemium-to-premium conversion, and continuous value generation for students.

---

# 2. Micro-optimization strategies

## 2.1 Kotlin

We defined three optimization scenarios for the Kotlin Android app. These scenarios were selected because they are directly related to the core value proposition of Worqee: fast access to schedules, friends availability, and academic progress tracking. The measurements were taken with Android Studio Profiler, comparing CPU and RAM behavior before and after the micro-optimization.

The Kotlin app follows the MVVM structure already defined in previous sprints. The optimized flows involve the UI layer built with Jetpack Compose, ViewModels using `StateFlow`, repositories that isolate data access, local persistence through cache/Room/SharedPreferences, and network synchronization through Retrofit/Firebase services.

### Measurement protocol

| Element | Description |
|---|---|
| Tool | Android Studio Profiler |
| Metrics | CPU activity, CPU core usage, Process Memory RSS, Total memory, Allocated memory, File Mappings, Shared memory, Swapped-Out memory |
| Comparison method | Each scenario was executed before and after the code-level optimization |
| Main goal | Reduce blocking work, reduce temporary object allocation, and display useful UI content earlier |
| Optimized layers | Repository, ViewModel, local cache/database, and Compose state rendering |
| Relevant architecture decisions | MVVM, Repository pattern, local caching, `viewModelScope`, `Dispatchers.IO`, and offline fallback |

---

## Scenario 1: Loading the friends list

The user opens the Friends section for the first time. The app retrieves the user's friends, calculates whether each friend is free or busy, and renders the friends list on the screen.

### Micro-optimization strategy

The original behavior was network-first. When the user opened the Friends screen, the app waited for the API response, parsed the full list of users into `User` objects, updated the local cache, and only then rendered the UI. This created a CPU peak and a memory spike because the app temporarily kept multiple representations of the same data: the raw API response, the parsed `User` objects, and the cache data.

The optimization was to move the Friends module toward a cache-supported loading strategy using Room. The app now uses a local database table for friends through `FriendDao`, `FriendEntity`, and `WorqeeDatabase`. The repository executes the loading operation inside `Dispatchers.IO`, so database and network work do not block the main thread. The `FriendsViewModel` receives the result and updates the UI through `StateFlow`.

Relevant classes:

| Class/file | Responsibility |
|---|---|
| `FriendsRepository.kt` | Retrieves friends from the API and falls back to local Room cache when needed |
| `FriendDao.kt` | Provides `getAll()`, `insertAll()`, and `deleteAll()` operations for cached friends |
| `FriendEntity.kt` | Represents the Room entity stored in the local database |
| `WorqeeDatabase.kt` | Defines the Room database and exposes `friendDao()` |
| `toFriendEntity.kt` | Maps between domain `User` objects and local database entities |
| `FriendsViewModel.kt` | Loads friends using `viewModelScope` and exposes UI state |
| `FriendsScreen.kt` | Displays friends, offline state, refresh button, route button, and common free-time action |

The optimized flow is:

```txt
User opens Friends screen
→ FriendsViewModel.loadFriends()
→ FriendsRepository.getFriends(userId, friendDao)
→ I/O work runs in Dispatchers.IO
→ Cached or remote data is converted into UI models
→ StateFlow updates the Compose UI
→ FriendsScreen renders available/busy friends
```

### Justification

This optimization reduces perceived latency and improves responsiveness because the UI is no longer fully dependent on completing all network and parsing work before rendering. Room also avoids unnecessary repeated parsing when cached data is available. Since local I/O and network calls run in `Dispatchers.IO`, the main thread remains focused on rendering.

### CPU Performance before optimization

<img width="1656" height="87" alt="image" src="https://github.com/user-attachments/assets/92c636b8-8bfa-43fc-9280-27cf925315a2" />

<img width="1663" height="705" alt="image" src="https://github.com/user-attachments/assets/04eae095-bc0e-4180-b5fe-3dbfa489cbf6" />

Before optimization, the CPU trace showed a sharp and sustained peak when the Friends screen was opened. This behavior matches the previous network-first flow: API call, response parsing, conversion into `User` objects, and cache update were executed as a single heavy loading sequence. Several CPU cores showed dense activity during the loading window, indicating concentrated processing work.

The main problem was not only the server request itself, but the fact that the UI had to wait while the app processed the complete response and updated internal state. This generated a longer critical section and increased CPU pressure during the first screen load.

### CPU Performance after optimization

<img width="1218" height="60" alt="image" src="https://github.com/user-attachments/assets/3e9aca20-678b-43ab-a932-b3aec8bbbb64" />

<img width="1218" height="518" alt="image" src="https://github.com/user-attachments/assets/f126a5f2-02b0-4103-901d-62b6c7af8ca3" />

After optimization, the CPU peak became shorter and less dense. The remaining peak corresponds mainly to synchronization and UI model construction, while the screen can already rely on locally available or previously cached data when possible. The main-thread-related core activity is less sustained, which indicates that the app is not blocking the UI for as long as before.

### RAM Performance before optimization

<img width="1606" height="304" alt="image" src="https://github.com/user-attachments/assets/bfaabd6b-1893-49f8-90e7-cf4d3339669c" />

Before optimization, memory increased because the app temporarily held the raw response, parsed `User` instances, and cached data at the same time. This produced a visible increase in Total and Allocated memory, followed by a sharp drop when garbage collection cleaned temporary objects.

This behavior shows that the old implementation created short-lived objects during the loading flow. These objects were necessary only during parsing and transformation, but they increased heap pressure during the most important user-perceived moment: opening the Friends screen.
bu
### RAM Performance after optimization

<img width="1600" height="302" alt="image" src="https://github.com/user-attachments/assets/4295cf6e-89f0-478d-9654-2b8bf576fc58" />

After optimization, Total memory remained close to the baseline and Allocated memory showed smoother bumps. This indicates lower heap pressure because cached objects can be read from Room and the app avoids reconstructing the entire data path from raw network data every time.

The memory graph no longer shows the same abrupt allocation and garbage-collection pattern. This means the app creates fewer temporary objects and keeps memory behavior more stable during friends loading.

---

## Scenario 2: Registering a grade and viewing the updated average

The user opens a subject, enters a grade with value and percentage, and waits for the updated average, risk state, progress bar, and pending-sync status.

### Micro-optimization strategy

The original behavior recalculated academic state by repeatedly traversing the grade list and updating several UI values after every change. The optimized approach centralizes grade operations in `GradesRepository` and keeps the subject state inside `SubjectGradesViewModel`. When a grade is added, the app mutates the subject, saves the user in cache, updates only the affected state, and then lets Compose recompose the UI from `StateFlow`.

Relevant classes:

| Class/file | Responsibility |
|---|---|
| `Subject.kt` | Contains `calculateAverage()`, `calculateProgress()`, `isAtRisk()`, and `getAddedPercentage()` |
| `GradesRepository.kt` | Handles add/delete/update objective operations and cache persistence |
| `SubjectGradesViewModel.kt` | Updates subject state, risk state, added percentage, offline state, and pending sync state |
| `SubjectGradesScreen.kt` | Displays objective, current average, progress, risk alert, offline banner, grade form, and grade list |
| `GradeUsageTracker.kt` | Tracks usage of grade-related events |
| `PendingSyncManager.kt` | Stores pending grade operations when the app is offline |

The optimized flow is:

```txt
User confirms grade
→ SubjectGradesViewModel.addGrade()
→ GradesRepository.addGrade()
→ New Grade is appended to the current Subject
→ User state is saved in cache
→ Analytics or pending sync is updated depending on connectivity
→ ViewModel updates only the subject/risk/percentage state
→ Compose redraws the affected UI
```

### Justification

This optimization reduces unnecessary temporary allocations and avoids rebuilding unrelated state. The app no longer needs to reconstruct the entire academic data model to show the updated average. Only the affected subject state is copied and exposed to the UI.

This matches the app's academic value proposition because students receive immediate feedback after registering a grade. The average, progress percentage, and risk alert are updated in the same screen without forcing the user to reload or navigate away.

### CPU Performance before optimization

<img width="1218" height="682" alt="image" src="https://github.com/user-attachments/assets/22f052b8-d493-4f9b-b098-f6ed656f1851" />

Before optimization, the CPU trace showed a visible peak when the grade was confirmed. This peak was caused by chained operations: grade insertion, average calculation, risk validation, cache update, and analytics/event handling.

The graph also shows that background services such as Firebase and Firestore continued working after the UI operation. This means that the CPU peak cannot be completely eliminated, because part of the work belongs to synchronization and telemetry. However, the local calculation and state-update section can still be optimized.

### CPU Performance after optimization

<img width="1219" height="680" alt="image" src="https://github.com/user-attachments/assets/937e0c76-4dcc-4f63-bd0a-43ed963a00c7" />

After optimization, the peak is still present because Firebase/analytics and cache persistence still run, but the CPU activity is narrower. This indicates that the local calculation and UI update portion finishes faster.

The optimization does not remove all background work, but it reduces the critical section that affects the user-perceived response. The app still performs the necessary persistence and tracking operations, but the average calculation and UI update require less sustained CPU activity.

### RAM Performance before optimization

<img width="1595" height="299" alt="image" src="https://github.com/user-attachments/assets/02d8d10f-c792-41e7-a4d3-d76b8fd29e42" />

Before optimization, Allocated memory showed a narrow spike after confirming the grade. This was caused by temporary objects created during recalculation, state updates, and persistence.

The spike was smaller than in the friends and schedule scenarios because registering a grade is a more localized operation. However, the graph still shows that the old implementation created enough temporary objects to trigger a visible memory increase.

### RAM Performance after optimization

<img width="1604" height="302" alt="image" src="https://github.com/user-attachments/assets/4bd3482c-080f-439c-887c-c0666032ba41" />

After optimization, memory remains almost flat. The only visible memory variation corresponds to the new `Grade` object and unavoidable UI state updates. The lack of a sharp garbage-collection drop suggests that the app creates fewer short-lived objects.

This confirms that the optimized flow is more efficient for a frequent academic action. Since users may register multiple grades during the semester, reducing allocation pressure in this feature improves the long-term responsiveness of the app.

---

## Scenario 3: Opening the weekly schedule

The user opens the main schedule view and waits until the weekly or daily schedule blocks are rendered.

### Micro-optimization strategy

The original behavior loaded and rendered the schedule as one full operation. The app selected the active schedule, traversed its subjects, extracted available days, and rendered class blocks. When schedule data came from remote or freshly parsed state, this caused a sustained CPU and memory peak because the schedule contains nested objects: `Schedule`, `Subject`, `Grade`, `Day`, classrooms, start hours, and end hours.

The optimization was to simplify the schedule rendering path. `ScheduleViewModel` now reads the active user state, selects the active schedule once, extracts only the subjects and available days needed by the UI, and stores them in `ScheduleUiState`. The UI then renders from this state instead of recomputing the full schedule structure during rendering.

Relevant classes:

| Class/file | Responsibility |
|---|---|
| `ScheduleViewModel.kt` | Selects the active schedule, extracts subjects, computes available days, and exposes `ScheduleUiState` |
| `ScheduleRepository.kt` | Provides access to active schedule and active subjects |
| `ScheduleScreen.kt` | Renders day/week view, schedule cards, class details, and view mode toggle |
| `ScheduleUiState.kt` | Stores title, subjects, available days, selected day, and view mode |
| `Subject.kt` | Stores class days, start/end hours, classrooms, grades, and metadata |
| `User.kt` | Holds the singleton user state used by the schedule flow |

The optimized flow is:

```txt
App opens Schedule screen
→ ScheduleViewModel.loadSchedule()
→ User singleton is read
→ Active schedule is selected once
→ Available days are computed once
→ ScheduleUiState is emitted
→ ScheduleScreen renders from state
```

### Justification

The optimization reduces repeated computation during UI rendering. Instead of recalculating available days and schedule structure inside the composable tree, the ViewModel prepares the state once. This keeps Compose rendering simpler and reduces unnecessary allocations when switching between daily and weekly views.

This optimization is important because the schedule screen is one of the main entry points of the app. Students open it frequently to check classrooms, times, and daily planning. A faster first render directly supports the app's value proposition.

### CPU Performance before optimization

<img width="1215" height="682" alt="image" src="https://github.com/user-attachments/assets/03007ab5-438b-4042-91bc-49b2dc5cf3d6" />

Before optimization, the CPU graph showed the largest sustained peak among the three scenarios. This is consistent with parsing and rendering a nested schedule model in one blocking sequence before the UI becomes useful.

Multiple CPU cores showed dense activity during the same time window, which indicates that the app was doing concentrated work to load, transform, and render the schedule data.

### CPU Performance after optimization

<img width="957" height="564" alt="image" src="https://github.com/user-attachments/assets/c8d9e220-3dd6-464d-a13c-8ce70bb0f817" />

After optimization, the CPU trace shows a narrower initial peak and a smaller later bump. The first peak corresponds to local state preparation and rendering; the second corresponds to synchronization or later update work.

The key improvement is that the UI becomes visible before all background synchronization work finishes. This reduces perceived loading time and avoids keeping the main rendering path occupied for several consecutive seconds.

### RAM Performance before optimization

<img width="1594" height="321" alt="image" src="https://github.com/user-attachments/assets/4346dbec-8962-45e8-8630-2855b3a89a5b" />

Before optimization, memory showed a sustained plateau because the app kept the nested schedule structure in memory while parsing and rendering the entire weekly view. Allocated memory remained elevated until the rendering process completed.

This behavior is expected in a heavy schedule-loading flow because each subject may contain days, start/end hours, classrooms, grades, and metadata. Keeping all temporary structures alive during rendering increased heap pressure.

### RAM Performance after optimization

<img width="1610" height="330" alt="image" src="https://github.com/user-attachments/assets/3f72ea6c-fa0d-4dbf-bf78-5a4c457f5fb7" />

After optimization, memory shows smaller and smoother bumps. This reflects a lower number of temporary objects and a cleaner separation between state preparation and UI rendering. The absence of abrupt garbage collection indicates lower heap pressure.

The optimized behavior is more appropriate for a screen that users open frequently, because it avoids a large memory plateau every time the app has to render the weekly schedule.

---

## Kotlin comparative summary

| Scenario | Main problem before optimization | Implemented micro-optimization | Evidence after optimization | Main impact |
|---|---|---|---|---|
| Friends list loading | Network-first loading, full API parsing, cache update before useful UI | Room-backed cache, repository loading in `Dispatchers.IO`, ViewModel state update through `StateFlow` | Shorter CPU peak and smoother RAM behavior | Faster perceived loading and lower memory pressure |
| Registering a grade | Grade insertion triggered repeated calculations and temporary state allocations | Centralized grade operation in `GradesRepository`, incremental subject state update in `SubjectGradesViewModel`, cache persistence after mutation | Narrower CPU peak and almost flat RAM graph | Faster average update and less garbage collection |
| Weekly schedule opening | Schedule parsing and rendering occurred as a heavy full-load sequence | `ScheduleViewModel` prepares `ScheduleUiState` once, extracting active schedule and available days before rendering | CPU peak split into smaller moments and lower RAM plateau | Faster first render and cleaner UI state management |

---

## 2.2 Flutter
### Flutter micro-optimization 

We defined four optimization scenarios for the Flutter app. These scenarios were selected because they are directly related to the core screens of the app: the calendar view, the match schedule feature, and the friends list. The measurements were taken with Android Studio Profiler, comparing CPU and RAM behavior before and after each micro-optimization.

The Flutter app follows the MVVM structure defined in previous sprints. The optimized flows involve the UI layer built with Flutter widgets, ViewModels using `ChangeNotifier`, and repositories that isolate data access.

### Measurement protocol

| Element | Description |
|---|---|
| Tool | Android Studio Profiler |
| Metrics | CPU activity, CPU core usage, Process Memory RSS, Total memory, Allocated memory, File Mappings, Shared memory, Swapped-Out memory |
| Comparison method | Each scenario was executed before and after the code-level optimization |
| Main goal | Reduce redundant computation per frame, reduce temporary object allocation, and keep the main thread free for rendering |
| Optimized layers | ViewModel, widget build methods, and data transformation logic |
| Relevant architecture decisions | MVVM, ChangeNotifier, AnimatedBuilder, local caching, and Isolate for background parsing |

---

## Scenario 1: Parsing color strings inside the calendar widget

The user opens the Schedule screen. The calendar view renders a grid of class blocks for the active week. Each block requires a background color derived from a hex string stored in the Materia entity. The color conversion ran every time the widget rebuilt.

### Micro-optimization strategy

The original behavior parsed the color string inside the calendar build method on every frame rebuild. Every time the ViewModel notified a state change, the app called string replacement and integer parsing to construct a Color object for every materia in the schedule. With a typical schedule of 5 to 8 subjects spread across multiple days, this meant 10 to 20 color-parsing operations per rebuild.

The optimization was to compute the color once per Materia instance by adding a cached getter to the Materia entity. The getter converts the hex string to a Color object and stores the result so subsequent calls return the already-computed value. The build method then reads the cached color without performing any string manipulation.

Relevant classes:

| Class/file | Responsibility |
|---|---|
| `calendar_view.dart` | Renders the weekly schedule grid and triggers color lookups on every rebuild |
| `materia.dart` | Defines the Materia entity; receives the new cached color getter |
| `home_schedule_viewmodel.dart` | Calls `notifyListeners()` after loading the schedule, triggering rebuilds |

The optimized flow is:

```
User opens Schedule screen
→ HomeScheduleViewModel loads schedule and calls notifyListeners()
→ AnimatedBuilder triggers CalendarView rebuild
→ Build method iterates over materias
→ materia.displayColor is read (already computed, no string parsing)
→ Widget tree is built with zero Color allocation per frame
```

### Justification

Color values for each materia never change during a session, so there is no reason to recompute them on every frame. Moving the conversion to a lazy getter ensures the work happens exactly once per materia instance and is then reused across all subsequent rebuilds. This keeps the calendar build method focused purely on layout work.

### CPU Performance before optimization
<img width="1610" height="330" alt="Scenario 2 before CPU" src="https://github.com/user-attachments/assets/fcca8043-67db-467d-bb67-dc36aeb33c51" />


Before optimization, the CPU trace showed a periodic burst pattern on CPU 0 each time the calendar view was rebuilt. These regular bursts correspond to the repeated string-parsing and object-construction calls inside the build method. Each rebuild triggered the full color-parsing loop for every materia in the active schedule, generating a visible and rhythmic CPU spike pattern across the timeline.

### CPU Performance after optimization
<img width="1610" height="330" alt="Scenario 2 after CPU" src="https://github.com/user-attachments/assets/b92ccf36-d96c-49af-b35e-98cc75a8ae22" />


After optimization, the periodic burst pattern disappears. CPU 0 shows a single brief burst at the initial load when getters are evaluated for the first time, followed by nearly silent activity for the rest of the timeline. The main thread no longer performs string manipulation during widget rebuilds, which reduces CPU pressure on every subsequent notification.

### RAM Performance before optimization
<img width="325" height="201" alt="6947621d-13cc-4df5-8515-8f47735ecae3" src="https://github.com/user-attachments/assets/c0ac47af-21be-4f2b-9768-b2807faaec37" />


Before optimization, the Allocated memory graph showed a sawtooth pattern: a series of small repeated bumps at regular intervals, each corresponding to a rebuild cycle that created new temporary String and Color objects. These objects were immediately discarded after rendering, producing visible allocation and garbage-collection cycles during normal calendar use.

### RAM Performance after optimization
<img width="320" height="201" alt="0f89f053-98c9-4608-b3b7-cd5149fe8907" src="https://github.com/user-attachments/assets/7b6e8bc9-1e4f-4a88-a99e-499b99d13ab9" />


After optimization, the sawtooth pattern is replaced by a single small bump at load time and a flat line afterwards. The Color objects are created once and retained by the getter. Subsequent rebuilds produce no measurable allocation increase, and the garbage collector is not triggered during normal calendar rendering.

---

## Scenario 2: Recomputing the grid end hour on every frame

The user opens the Schedule screen and the calendar grid renders. The grid must determine how many hour rows to draw based on the latest class end time in the schedule. In the original implementation, this upper bound was recalculated by iterating over all materias on every call to the grid builder.

### Micro-optimization strategy

The original behavior computed the maximum end hour inside the grid build method using a nested loop that iterated over every materia and every one of its end-time entries. This loop ran on every rebuild triggered by AnimatedBuilder, even when the schedule data had not changed at all.

The optimization was to compute the end hour once when the schedule is loaded inside the ViewModel and expose it as a cached property. The grid builder then reads the precomputed value directly, eliminating the nested loop from the render path entirely.

Relevant classes:

| Class/file | Responsibility |
|---|---|
| `calendar_view.dart` | Renders the hour grid and previously recomputed the end hour on every rebuild |
| `home_schedule_viewmodel.dart` | Loads the active schedule; receives the new precomputed end-hour property |

The optimized flow is:

```
HomeScheduleViewModel loads schedule
→ dynamicEndHour is computed once from all materias
→ notifyListeners() is called
→ AnimatedBuilder triggers CalendarView rebuild
→ Grid builder reads precomputed dynamicEndHour directly
→ Grid renders the correct number of hour rows
```

### Justification

The grid end hour depends only on the schedule data, which does not change between rebuilds. Computing it inside the render method tied an O(n×m) loop to the frame rate of the UI. Moving this calculation to the ViewModel ensures it runs once per schedule load and is then available as a simple property read during rendering.

### CPU Performance before optimization
<img width="1610" height="330" alt="Scenario 3 before CPU" src="https://github.com/user-attachments/assets/25ecdc53-76f2-4d83-a708-5408b7047da7" />


Before optimization, the CPU trace showed repeated bursts on CPU 0 aligned with every rebuild of the calendar view. The nested loop over all materias and their end-hour arrays generated sustained CPU activity each time the AnimatedBuilder fired. The pattern was clearly periodic, reflecting the rebuild frequency driven by ViewModel notifications.

### CPU Performance after optimization
<img width="1610" height="330" alt="Scenario 3 after CPU" src="https://github.com/user-attachments/assets/a99ada3e-668b-4dbe-b30b-70611b7a4779" />

After optimization, the CPU trace shows a single brief burst at the moment the schedule loads, followed by minimal activity. The grid now reads the precomputed value on each rebuild without entering any loop. Subsequent notifications produce significantly shorter and less dense CPU bursts on the main thread.

### RAM Performance before optimization
<img width="576" height="201" alt="7020c509-f6ee-40e6-9667-44b632b04e31" src="https://github.com/user-attachments/assets/3a87d230-9922-4a64-9bbb-47e8d2547f92" />

Before optimization, Allocated memory showed small periodic bumps corresponding to the temporary loop variables and intermediate integer values created inside the grid builder on each rebuild. The sawtooth pattern was consistent with the rebuild frequency of the AnimatedBuilder.

### RAM Performance after optimization
<img width="1610" height="330" alt="Scenario 3 after RAM" src="https://github.com/user-attachments/assets/9b271166-8d88-4cff-957d-5ffb01ef38c7" />


After optimization, memory shows a single small bump at load time and a flat, stable line throughout normal interaction. No repeated temporary allocations occur during rendering because the loop no longer runs inside the build method.

---

## Scenario 3: Allocating slot candidate objects inside the match schedule loop

The user opens a friend's detail screen and navigates to the match schedule view, which calculates the next common free time window between the user and the selected friend. The original implementation instantiated a helper object for each candidate time slot evaluated during the search.

### Micro-optimization strategy

The original behavior created a SlotCandidate object inside the evaluation loop, allocating a new instance on the heap for every time slot checked across both schedules. In a typical schedule with 5 to 8 subjects spread across multiple days, this loop could evaluate dozens of candidate slots, producing a burst of short-lived objects on the heap immediately after the network response arrived.

The optimization was to replace the SlotCandidate class with primitive local variables declared outside the loop. The same logical state — candidate start time, end time, and day — is tracked using integer and Dia variables that are reassigned on each iteration without any heap allocation.

Relevant classes:

| Class/file | Responsibility |
|---|---|
| `match_schedule_viewmodel.dart` | Computes the next common free slot after receiving both schedules from the network |
| `match_repository.dart` | Fetches the match schedule data from the backend |

The optimized flow is:

```
User opens match schedule view
→ MatchScheduleViewModel requests both schedules
→ Network response arrives
→ Common slot search loop runs with primitive variables only
→ Best slot is identified and exposed to the UI
→ MatchScheduleScreen renders the result
```

### Justification

The SlotCandidate objects were created and discarded within a single execution of the search loop. They were never stored, shared, or used outside the loop body. Replacing them with reassignable primitive variables removes all heap pressure from this path. The logic is equivalent but the Dart garbage collector is never involved, which reduces the post-network-response memory spike to the minimum necessary.

### CPU Performance before optimization
<img width="1610" height="330" alt="Scenario 4 before CPU" src="https://github.com/user-attachments/assets/77a17636-1b5b-4a7b-af34-c538a0384742" />


Before optimization, the CPU trace showed an idle period while waiting for the network response, followed by a dense and concentrated burst on CPU 0 and CPU 1 once the response arrived. This burst corresponds to the object-allocation loop evaluating all slot candidates. The compute phase was noticeably longer than necessary, indicating that object construction added significant overhead on top of the actual comparison logic.

### CPU Performance after optimization
<img width="1610" height="330" alt="Scenario 4 after CPU" src="https://github.com/user-attachments/assets/4722a58d-334f-480f-b31a-3e640897938e" />


After optimization, the same idle period is present during the network wait. The burst after the response is still visible but substantially shorter and less dense. The compute phase now consists only of primitive comparisons and variable reassignment, which completes significantly faster than the previous object-creation loop.

### RAM Performance before optimization
<img width="1610" height="330" alt="Scenario 4 before RAM" src="https://github.com/user-attachments/assets/4cbd1168-2a38-4c10-a09b-70717d7a2200" />

Before optimization, the memory graph was flat during the network wait and then showed a sharp spike in both Total and Allocated memory immediately after the response arrived. This spike was followed by an abrupt drop when the garbage collector reclaimed all the discarded SlotCandidate instances. The pattern was a clear allocation burst followed by a GC cliff.

### RAM Performance after optimization
<img width="473" height="201" alt="28b42b04-bb69-4358-a17c-a3d80f948bbc" src="https://github.com/user-attachments/assets/9f1ead87-ccb2-4ec2-815d-2559a58fab1f" />

After optimization, the memory graph remains flat during the network wait and shows only a small smooth increase after the response arrives. The GC cliff pattern disappears because no temporary objects are created. The small residual bump corresponds only to the result state being stored in the ViewModel, which is expected and unavoidable.

---

## Scenario 4: Allocating decoration objects inside the friend card widget

The user opens the Friends screen. The app renders a scrollable list of friend cards, each showing the friend's avatar, username, and availability badge. Every time FriendsViewModel calls notifyListeners — at load start, load end, and on pull-to-refresh — the AnimatedBuilder triggers a full rebuild of every friend card in the list.

### Micro-optimization strategy

The original implementation declared the card decoration, shadow, and semi-transparent colors inside the widget build method. This meant Flutter allocated a new BoxDecoration object, a new BoxShadow object, and multiple Color objects for every card on every rebuild. With 15 to 20 friends in the list and 3 notification calls per load cycle, this produced over 180 short-lived objects per navigation to the Friends screen.

The optimization was to promote these values to static constant declarations at the class level. Flutter creates each object exactly once for the entire app lifetime and reuses the same reference on every rebuild.

Relevant classes:

| Class/file | Responsibility |
|---|---|
| `friends_screen.dart` | Contains the friend card widget that is rebuilt for each friend in the list |
| `friends_viewmodel.dart` | Calls `notifyListeners()` on every load and refresh, triggering card rebuilds |

The optimized flow is:

```
notifyListeners() fires
→ AnimatedBuilder triggers FriendsScreen rebuild
→ ListView calls the item builder for each friend
→ Friend card build method runs
→ Static decoration and color references are read directly from memory
→ Flutter diffs the widget tree and updates only changed nodes
→ List renders with zero BoxDecoration or Color heap allocation
```

### Justification

The card decoration and avatar background color are purely static values. They do not depend on any instance state and never change between rebuilds or between cards. There is no reason for these objects to be recreated on every frame. Promoting them to static ensures that the Dart garbage collector is never involved in the normal rendering path of the Friends list. Since this screen is one of the most frequently visited in the app, reducing allocation pressure here improves long-term responsiveness.

### CPU Performance before optimization
<img width="1610" height="330" alt="Scenario 5 before CPU" src="https://github.com/user-attachments/assets/462d4689-cf92-4fcf-9e90-12180f220c0a" />

Before optimization, the CPU trace showed small but repeated bursts on CPU 0 aligned with each notifyListeners call. These bursts correspond to the full widget rebuild where every friend card executed its build method including BoxDecoration and Color construction. With 15 to 20 cards in the list, each notification generated a visible cluster of work on the main thread.

### CPU Performance after optimization
<img width="1610" height="330" alt="Scenario 5 after CPU" src="https://github.com/user-attachments/assets/ec61b536-2132-4d96-bfdb-f2387acaa5c5" />


After optimization, the CPU bursts at each notification are visibly shorter and less dense. The main thread no longer spends time constructing decoration objects per card and instead reads static references directly. The periodic pattern is still present because rebuilds still occur, but the per-card work is reduced to widget diffing only.

### RAM Performance before optimization
<img width="576" height="201" alt="6bccf0cd-cde6-4a46-b656-f66274cd2125" src="https://github.com/user-attachments/assets/8e766553-e224-4a26-9760-8fd606e5e909" />


Before optimization, Allocated memory showed a sawtooth pattern with three small bumps corresponding to the three notification calls during a single load cycle. Each bump represents the heap filling with short-lived decoration and color objects across all cards, followed by a small drop as the garbage collector reclaimed them.

### RAM Performance after optimization
<img width="565" height="201" alt="3c4bdae4-7f27-4f7c-bbd5-da10c2d5d0c2" src="https://github.com/user-attachments/assets/7a7b05c7-cc39-4c32-a8e8-128ce3ce56fc" />

After optimization, the sawtooth pattern disappears. Allocated memory shows only a small bump at the initial load when static fields are initialized once and remains flat for all subsequent notifications. The garbage collector is not triggered during normal list rendering.

---

## Flutter comparative summary

| Scenario | Main problem before optimization | Implemented micro-optimization | Evidence after optimization | Main impact |
|---|---|---|---|---|
| Color string parsing in the calendar | String parsing and Color construction called for every materia on every widget rebuild | Lazy cached getter in Materia entity; color computed once per instance | Periodic CPU burst pattern eliminated; sawtooth RAM pattern replaced by flat line | Zero string manipulation during calendar frame rendering |
| End hour loop inside the grid builder | Nested loop over all materias ran inside the render method on every rebuild | Loop moved to HomeScheduleViewModel and exposed as a precomputed property | Single initial CPU burst instead of periodic pattern; flat RAM after load | Grid render path reduced to a single property read |
| SlotCandidate object allocation in match loop | New object allocated per evaluated time slot after every network response | Replaced class with primitive local variables reassigned in place | Shorter post-network CPU burst; GC cliff pattern eliminated from RAM graph | No heap allocation during the common-slot search loop |
| Decoration objects inside the friend card build method | New BoxDecoration, BoxShadow, and Color objects created for every card on every notification | Promoted to static constant declarations at class level; created once per app lifetime | Shorter CPU bursts per notification; sawtooth RAM pattern replaced by flat line | Zero decoration allocation during Friends list rendering |


---

# 3. Implemented views during this Sprint

## 3.1 Kotlin

During this sprint, the Kotlin app focused on improving the views connected to academic planning, grades, and social coordination. These views are implemented with Jetpack Compose and follow the MVVM structure defined in previous sprints.

| View | File | Description | Sprint 4 relevance |
|---|---|---|---|
| Friends view | `FriendsScreen.kt` | Displays friends grouped by availability, allows refreshing, searching users, sending friend requests, opening route navigation, and finding common free time | Used in Scenario 1 optimization |
| Schedule view | `ScheduleScreen.kt` | Displays the active schedule in day/week mode, with class blocks, classroom information, and navigation controls | Used in Scenario 3 optimization |
| Grades view | `GradesScreen.kt` | Displays the list of subjects, progress indicators, and required grade calculation | Related to the academic business questions |
| Subject grades view | `SubjectGradesScreen.kt` | Allows adding/deleting grades, updating objective grade, showing current average, progress, risk alert, offline state, and pending sync | Used in Scenario 2 optimization |
| Login view | `LoginScreen.kt` | Handles authentication and registration flow | Supports the user session required by the optimized flows |
| To-do / create subject flow | `ToDoListScreen.kt` | Supports the creation or management of academic items | Supports the academic persistence feature |

---

## 3.2 Flutter

| View | File | Description |
|---|---|---|
| Friends view | friends_screen.dart | Displays the friends list with real-time availability badges, supports refreshing, opening friend requests, and navigating to each friend's detail |
| Friend detail view | friend_detail_screen.dart | Shows a friend's active schedule, calculates the next common free time window, and allows sharing the user's GPS location via webhook |
| Schedule view | calendar_view.dart | Displays the user's active schedule in a weekly grid (Mon–Fri, 6am–6pm) with color-coded class blocks, classroom info, and offline support via cache | 
| Grades view | grades_screen.dart | Displays the list of subjects from the active schedule with weighted average per subject, progress indicators, and overall GPA | 
| Subject grades view | subject_grades_screen.dart | Allows adding/deleting grade entries, updating weights, showing current weighted average, academic risk alerts, and offline state with local SQLite persistence | 
| Login view | login_screen.dart | Handles Firebase + backend authentication, registration with profile photo upload, and session restoration from SharedPreferences |
| NRC / Add subject view | nrc_screen.dart | Allows searching and adding subjects to the active schedule by NRC code, showing a subject preview before confirming |
| Requests view | requests_screen.dart | Manages incoming friend requests (accept/reject) and allows searching for new users by name or email |
| To do view | toDo_screen.dart | Manages user task like a check list that user has to do in semester |
Subject detail view | subject_detail_screen.dart | Displays detailed information about a selected subject from the user's own schedule, including classrooms, weekly sessions, time intervals, course period, and total weekly class load

---

# 4. Functionalities

## 4.1 Kotlin

| Functionality | Description | Related files | Related scenario/business question |
|---|---|---|---|
| Load friends list | Retrieves and displays the user's friends with availability status | `FriendsRepository.kt`, `FriendsViewModel.kt`, `FriendDao.kt`, `WorqeeDatabase.kt`, `FriendsScreen.kt` | Scenario 1; friend availability and schedule coordination |
| Cache friends locally | Stores friends in Room to provide fallback and reduce repeated network/parsing work | `FriendDao.kt`, `FriendEntity.kt`, `WorqeeDatabase.kt`, `toFriendEntity.kt` | Scenario 1; performance and offline support |
| Show friend availability | Calculates if each friend is free or busy according to their active schedule and current time | `FriendsViewModel.kt` | Business question: free-time coordination |
| Find common free time | Computes common availability windows from friends' schedules | `FriendsViewModel.kt`, `FriendsScreen.kt` | Business question: common free time |
| Open route to nearest university building | Builds a Google Maps walking route from the user's current location to the nearest predefined university building | `FriendsViewModel.kt`, `FriendsScreen.kt` | Feature from Sprint 2/3 |
| Add friend by username | Searches a user and sends a friend request | `FriendsRepository.kt`, `FriendsViewModel.kt`, `FriendsScreen.kt` | Social growth / friend network feature |
| Display active schedule | Loads the active schedule and renders day/week views | `ScheduleViewModel.kt`, `ScheduleScreen.kt`, `ScheduleRepository.kt` | Scenario 3 |
| Toggle day/week schedule view | Lets the user switch between selected day and full week visualization | `ScheduleViewModel.kt`, `ScheduleScreen.kt` | Scenario 3 |
| Display classroom and class blocks | Shows subject blocks with time and classroom information | `ScheduleScreen.kt`, `Subject.kt` | Value proposition: reduce repeated portal checks |
| Register grade | Adds a new grade with value and percentage to a subject | `SubjectGradesViewModel.kt`, `GradesRepository.kt`, `SubjectGradesScreen.kt` | Scenario 2 |
| Delete grade | Removes a grade from a subject and updates the cached user state | `SubjectGradesViewModel.kt`, `GradesRepository.kt`, `SubjectGradesScreen.kt` | Scenario 2 |
| Update objective grade | Lets the user define the target grade for a subject | `SubjectGradesViewModel.kt`, `GradesRepository.kt`, `SubjectGradesScreen.kt` | “What do I need to pass?” |
| Calculate current average | Computes the weighted current average from registered grades | `Subject.kt`, `GradesRepository.kt`, `GradesViewModel.kt` | Business question: current average in subject X |
| Calculate progress | Computes progress toward the subject objective | `Subject.kt`, `SubjectGradesScreen.kt` | Academic progress tracking |
| Show risk alert | Shows a warning when the student has enough graded percentage and a low average | `Subject.kt`, `SubjectGradesViewModel.kt`, `SubjectGradesScreen.kt` | Academic risk functionality |
| Offline grade handling | Stores pending grade operations when there is no connectivity | `GradesRepository.kt`, `PendingSyncManager.kt`, `SubjectGradesScreen.kt` | Offline support |
| Track grade usage | Sends grade-related usage events when online | `GradeUsageTracker.kt`, `GradesRepository.kt` | Type 3 business question |

---

## 4.2 Flutter

Functionality | Description | Implemented Sprint
-- | -- | --
User Login | Authenticate users into the app | Sprint 2
User Registration | Create new user accounts | Sprint 3
Profile Management | View and edit user profile information | Sprint 3
Calendar View | Display the user’s schedule in calendar format | Sprint 2
Friend List | Show the list of added friends | Sprint 2
Friend Detail View | Display detailed information about a friend | Sprint 2
Friend Schedule View | Display a friend’s schedule and availability | Sprint 2
Match Schedule | Generate a shared free-time schedule between users | Sprint 2
Friend Requests | Manage incoming and outgoing friend requests | Sprint 2
Search Availability | Search for users based on availability | Sprint 3
Navigation System | Navigate between app screens and modules | Sprint 2
NRC Search | Search schedules/courses using NRC codes | Sprint 3
Authentication State Management | Maintain logged-in user state across sessions | Sprint 3
Profile Image Handling | Load and manage user profile pictures | Sprint 3
Create task in to do list | Create a task in user list to do activity and allows to put check | Sprint 4
To do list | Display to do activities for the user | Sprint 4
Delete a friend | User is able to delete a friend | Sprint 4
Put grades | Put grades for each subject and calculates the final grade | Sprint 4
Display grades | User is able to view all grades that he put | Sprint 4
Subject Detail View | Allows the user to tap a subject from their own schedule and view detailed information such as classrooms, sessions, time intervals, and course period | Sprint 4
Weekly Subject Load Calculation | Calculates how many weekly class hours a selected subject requires based on its start and end times | Sprint 4


## Eventual Connectivity Strategy

The application was designed considering that mobile devices may frequently experience unstable or intermittent internet connections. For this reason, several screens and features are capable of working with degraded connectivity scenarios, allowing the user to continue interacting with the application even when the backend is temporarily unavailable.

### Session Recovery
When the application starts, it first checks whether there is a locally stored session using SharedPreferences. If valid session information exists, the user can access the application immediately without requiring a new login request. This reduces startup latency and allows limited offline usage.

### Friends Module
The Friends screen supports degraded connectivity by using locally cached friend information. If the backend request fails, the application still displays the last successfully retrieved friend list instead of showing an empty screen. Once connectivity is restored, the local cache is synchronized with the newest server data.

### Schedule and Match Features
The Schedule and Match Schedule features rely heavily on backend synchronization, but they also support fallback scenarios. Previously retrieved schedules are serialized and stored locally, allowing users to continue viewing their own schedule and previously generated free-gap matches even when the network is unavailable.

### Search Features
Features such as NRC search or availability search require active backend communication. However, the application stores recent searches locally to improve user experience and reduce repetitive requests. In offline scenarios, the app provides informative feedback instead of failing silently.

### Image Loading
Profile images use asynchronous network image loading. If connectivity is unavailable, the application displays cached images whenever possible or uses placeholder images as fallback content.

---

## Local Storage Strategy

The local storage strategy is used for data that is:

- private to the application,
- lightweight or serialized,
- necessary during startup,
- or useful for offline and fallback scenarios.

The Flutter application mainly uses SharedPreferences and serialized local storage mechanisms to persist important information between sessions.

### Stored Data

| Data | Storage Mechanism | Purpose |
|---|---|---|
| Session token / user identifier | SharedPreferences | Allows persistent login and session recovery |
| User profile snapshot | SharedPreferences (serialized JSON) | Reduces unnecessary profile requests during startup |
| Friends list snapshot | Local serialized cache | Allows fallback visualization when offline |
| Schedule snapshot | Local serialized cache | Allows schedule visualization without internet |
| Match schedule results | Local serialized cache | Preserves generated free-gap matches |
| Recent searches | SharedPreferences | Improves UX and reduces repetitive queries |
| App preferences | SharedPreferences | Stores lightweight user configuration |

### SharedPreferences Usage
SharedPreferences is mainly used for lightweight key-value persistence such as session tokens, user IDs, application preferences, and serialized snapshots of small objects.

### Serialized Local Cache
For larger structures such as schedules or friend lists, the application serializes objects into JSON strings and stores them locally. This allows fast recovery of previously loaded information without requiring immediate backend synchronization.

### Offline-Oriented Design
The local storage strategy enables partial offline functionality. Even when connectivity is unavailable, users can still access previously loaded schedules, friends, and profile information.

---

## Multi-threading Strategy

The Flutter application uses asynchronous programming mechanisms such as `Future`, `async/await`, and isolates to prevent blocking the UI thread during lengthy operations.

Since mobile applications must maintain a responsive graphical interface, all network requests, local storage operations, image loading, and heavy computations are executed asynchronously.

### Async/Await Operations
Most backend communication is implemented using asynchronous Future-based operations. While data is being retrieved from the backend, the application continues responding to user interactions without freezing the interface.

For example, when the schedule screen reloads data from the backend, the user can still navigate through the Friends or Profile sections while the request is processed in the background.

### Loading States
During asynchronous operations, the application displays loading indicators such as circular progress indicators. This provides visual feedback while maintaining responsiveness.

### Isolates
For potentially expensive computations, such as generating shared free-gap schedules between multiple users, isolates may be used to move heavy processing outside the main UI thread. This prevents lagging and improves performance on lower-end devices.

### Background Tasks
Caching, image retrieval, and local serialization/deserialization processes are also executed asynchronously to minimize interruptions in the user experience.

### UI Responsiveness
The overall multithreading strategy ensures that lengthy operations never block the main thread, preventing freezes, lagging interfaces, or ANR-like behaviors.

---

## Caching Strategy

The application implements several caching strategies to improve performance, reduce unnecessary backend communication, and provide fallback content during connectivity failures.

### Session Recovery
**Cache falling back to network**

When the application starts, it first attempts to restore the user session using locally cached information. Only if the cache is unavailable or invalid does the application perform a backend authentication request.

### Friends Screen
**Cache then network**

Previously cached friend data is displayed immediately when the screen opens. Afterwards, a network request updates the information in the background. If new data is retrieved successfully, both the UI and the local cache are updated.

### Schedule Screen
**Network falling back to cache**

The application prioritizes retrieving the most recent schedule from the backend. However, if the request fails, the last cached version is displayed to maintain usability.

### Match Schedule Feature
**Cache-first for generated matches**

Generated free-gap matches are stored locally after creation. If the user revisits the feature, the cached result can be displayed immediately before recalculating or requesting updated information.

### Profile Images
**Image caching**

The application uses Flutter network image caching mechanisms to avoid repeatedly downloading profile images. Once an image has been retrieved successfully, it can be reused locally to improve loading speed and reduce bandwidth consumption.

### Search Features
**Temporary query cache**

Recent searches and frequently requested information may be cached temporarily to reduce repetitive backend requests and improve perceived responsiveness.

### Generic Fallback States
If neither the network nor the cache can provide useful information, the application displays informative fallback states instead of broken screens or crashes. This improves reliability and user experience during failure scenarios.


---

# 5. Business questions

## 5.1 Kotlin

| # | Business question | Type | Implemented evidence in Kotlin | Related feature |
|---|---|---|---|---|
| 1 | Is the average loading time of a friend's schedule greater than our target? | Type 1 | Profiling of friends/schedule loading before and after optimization | Friends list and schedule loading |
| 2 | Does the average calculation time of the function “What do I need to pass?” exceed our target? | Type 1 | Grade calculation flow optimized through `Subject.calculateAverage()`, `GradesRepository.calculateRequiredGrade()`, and `SubjectGradesViewModel` state updates | Grade calculator |
| 3 | What times of day are there more students free near the university? | Type 2 | Friend availability is calculated from active schedules and current time in `FriendsViewModel` | Friends availability |
| 4 | How many friends have gaps between 12–2 pm this week? | Type 2 | The common free-time logic processes friends' busy blocks and computes available windows | Common free-time finder |
| 5 | What is my current average in subject X? | Type 2 | `Subject.calculateAverage()` computes the weighted current average and the UI displays it in `SubjectGradesScreen` | Grades screen |
| 6 | How frequently is the functionality of recording grades being used? | Type 3 | `GradeUsageTracker.trackGradeAdded()` is called when a grade is added online; offline actions are kept in `PendingSyncManager` and synchronized later | Grade usage analytics |
| 7 | Does the social function generate invitations and new registrations? | Type 3 | `FriendsRepository.sendFriendRequest()` and `registerRequestMetric()` support friend-request activity tracking | Add friend / friend request |

---

## 5.2 Flutter

| # | Business Question | Type | Implemented Sprint |
|---|-------------------|------|--------------------|
| 1 | Is the average loading time of a friend's schedule greater than our target (1ms)? | Type 1 | Sprint 2 |
| 2 | Which days show the greatest overlap in friends days off? | Type 2 | Sprint 2 |
| 3 | Does the social function (friends) generates invitations and new registrations? | Type 3 | Sprint 2 |
| 4 | What is the next common free slot between me and this friend? | Type 2 | Sprint 3 |
| 5 | How long does it take a user to fully build their academic schedule? | Type 2 | Sprint 3 |
| 6 | How many friends have gaps between 12–2 pm this week? | Type 2 | Sprint 3 |
| 7 | We are a restaurant business near the university that analyzes student mobility patterns. What are the peak days and class start times with the highest concentration of busy users around the university? | Type 4 | Sprint 4 |
| 8 | How frequently do users use the GPS location-sharing feature to coordinate with friends free slots | Type 3 | Sprint 4 |
9 | How many weekly class hours does subject X require in my current schedule? | Type 2 | Sprint 4

---

# 6. Ethics Video

[Ethics Video](https://youtu.be/HOLf2bJ8faY)