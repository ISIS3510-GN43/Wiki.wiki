# Sprint 3

* Samuel Rodriguez
* Nicolas Gonzalez
* Jose Rojas
* Andres Betancourth
* David Quiroga
* Samuel Escobar

# 1. Sprint 3 scope

This Sprint 3 section complements the Sprint 2 material documented previously.  
For this sprint, the goal is not to redefine the whole architecture again, but to document and implement the technical strategies required by the course for a mobile app running under realistic conditions: eventual connectivity, local storage, caching, and multi-threading. (Mario told us to improve this point)

Sprint 3 is built on top of the Kotlin features already reported in Sprint 2, and this section explains how those features behave when connectivity is unstable, when local persistence is needed, and when long operations must be executed without blocking the UI thread.

For Flutter mobile app, all reequeriments of Sprint 2 was implemented and improved. For this section we use caching strategies, multi-threading methods and cache images functionalities.

# 2. Features from Sprint 2 continued in Sprint 3

The following Kotlin features from Sprint 2 remain active in Sprint 3 because they require connectivity-aware behavior, local persistence, caching, or concurrency strategies:

| Feature | Description | Why it matters in Sprint 3 |
|---|---|---|
| User password login screen | Allows authentication with email and password | Requires local session recovery and startup behavior |
| Shows if friends are free or busy | Displays friends availability according to schedule context | Requires cache-aware loading and connectivity fallback |
| Button that shows the gap | Displays available gap/free time in the schedule | Requires local data availability and responsive loading |
| Best route to the University | Retrieves GPS location and opens Google Maps with the route | Requires informative behavior when connectivity is unavailable |
| Create subject and load into a database | Creates academic data and persists it remotely | Requires connectivity-aware error handling and preservation of user input |
| Grades and academic calculations | Displays grades and academic progress | Requires concurrency for long or repeated processing and local persistence decisions |

FLUTTER

| Feature | Description | Why it matters in Sprint 3 |
| --- | --- | --- |
Login and register | It allows the user to register or log in upon entering the application. | It's important to follow this in this sprint because it's essential for UX that the user doesn't have to log in every time they enter, but rather that their login information is saved.
Friends list screen | It allows the user to see all their friends. | Requires network fallback, cache, and offline-friendly behavior
User schedule screen | Shows the user's active schedule | Requires network fallback, cache, and offline-friendly behavior to see the offline schedule 
Friend schedule screen | Shows the selected friend’s active schedule | Requires network fallback, cache, and offline-friendly behavior
Match schedule screen | Shows shared free-time blocks between user and friend | Requires cached schedules and concurrent loading of both schedules

# 3. Business Questions implemented in Sprint 3

The following Business Questions are new in Sprint 3 and are different from the ones reported in Sprint 2.

kotlin: 

1. How frecuently is being used the functionality of recording grades? (type 3) (Samuel Escobar)

2. I loading time of a friend's schedule greater than our target (1ms)? Type 1 remake -> “What percentage of executions of the function ‘what do I need to pass?’ exceed 100 ms, and what is the maximum observed execution time?” and What percentage of friend schedule loads exceed 300 ms, and what is the maximum observed loading time? Type 1 (remade, Mario told us that the BQ was wrong) (Jose Rojas)

3. Does the social function (friends) generates invitations and request to be friends? - Type 3 (Samuel Rodríguez)


flutter:

1. What is the next common free slot between me and this friend? - Type 2 (Andrés Molano)

2. How long does it take a user to fully build their academic schedule? - Type 2 (David Quiroga)

3. How many friends have gaps between 12–2 pm this week? - Type 2 (Nicolas Gonzalez)

# 4. Eventual connectivity strategy

The eventual connectivity strategy of the Kotlin app is based on the idea that the mobile app must not assume permanent internet access.  
Instead, each critical feature has an explicit behavior for offline, intermittent, or recovery scenarios.

The general principles used in this sprint are:
- avoid blocked or frozen screens,
- avoid leaving empty content when valid local data exists,
- show informative messages instead of generic errors,
- preserve the most recent valid local data,
- and make the app behavior clear to the user.

For Flutter the eventual connectivity strategies was implemented like a mechanism to warning the user or to keep the app totally function. If the user doesn't have connectivity, we implemented strategies like notifications and caching.
- Caching strategies were implemented to avoid the empty screens or infinite loads of schedule of the user. When you login into the app, the first interaction call the backend but automatically the schedule is storage into Preference strategy, so if the user doesn't have connection, the caching should be used to show the last schedule loaded.
- Show informative messages instead of generic errors to mention to user what is the exact problem in a function. If the password or email are incorrect, the system notify that crendential are wrong, if when the user send an invitation request to a friend and have error, we mention the exact exception, etc.

## 4.1 Quality scenarios (Kotlin / Flutter)

### Quality Scenario 1 — Lack of internet connection during session recovery

**Scenario name**  
Lack of internet connection during session recovery

**Quality attributes involved**  
Eventual connectivity, resilience, usability

**App status and context**  
The user opens the app and the app attempts to restore the previous session.

**Changes in the context**  
The device has no internet connection when the app starts.

**System reaction**  
The app first tries to recover the minimum session reference from local storage. If a valid local session reference exists, the app restores the user context locally and allows access to the main flow. If there is no local session data, the app redirects the user to login and shows an informative message instead of leaving the app blocked.

---

### Quality Scenario 2 — Intermittent connectivity while loading friends data

**Scenario name**  
Intermittent connectivity while loading friends data

**Quality attributes involved**  
Eventual connectivity, resilience, availability

**App status and context**  
The user opens the Friends module to consult friends availability.

**Changes in the context**  
The request starts with connectivity, but the connection becomes unstable or fails before the network response arrives.

**System reaction**  
If cached friends data exists, the app displays the cached version first and keeps the screen usable. If fresh data arrives later, both cache and UI are updated. If the request fails completely, the app preserves cached data and informs the user that the displayed information may be outdated.

---

### Quality Scenario 3 — No connection and no cached content available

**Scenario name**  
No connection and no cached content available

**Quality attributes involved**  
Eventual connectivity, usability, robustness

**App status and context**  
The user opens a feature that depends on remote data for the first time.

**Changes in the context**  
The device is offline and there is no local cache yet.

**System reaction**  
The app does not crash and does not keep an endless loading state. Instead, it shows a clear offline message, explains that the content could not be loaded, and offers a retry action.

---

### Quality Scenario 4 — Friend schedule unavailable due to lost connection

**Scenario name**  
Friend schedule unavailable due to lost connection

**Quality attributes involved**  
Eventual connectivity, resilience, usability, availability

**App status and context**  
The user is inside the Friends module and selects a friend to view their schedule. The app opens the friend detail screen and tries to load the selected friend’s active schedule from the backend.

**Changes in the context**  
The device loses internet connection or the backend request fails before the friend schedule is retrieved.

**System reaction**  
The app first tries to recover the last valid friend schedule from local cache. If cached data exists, the app displays it in the calendar view and shows a visible message indicating that saved data is being used because remote refresh was not available. If no cached schedule exists, the app does not crash or show a blank screen; instead, it displays an informative error message and a retry option.

---

### Quality Scenario 5 — Match schedule opened with intermittent connectivity

**Scenario name**  
Match schedule opened with intermittent connectivity

**Quality attributes involved**  
Eventual connectivity, performance, resilience, responsiveness

**App status and context**  
The user is viewing a friend’s schedule and presses the match button to find common free time between their own schedule and the friend’s schedule.

**Changes in the context**  
The connection becomes unstable while the app is preparing the match. The app needs both the user’s active schedule and the friend’s active schedule before opening the match view.

**System reaction**  
The app loads both schedules asynchronously and concurrently using `Future.wait`, avoiding sequential waiting and keeping the UI responsive. If the network request succeeds, the fresh schedules are used and cached. If one or both requests fail, the app attempts to recover the latest cached schedules. If enough cached data exists, the match view is opened using saved information and the user is informed that the result may be outdated. If required data is not available, the app shows a clear message instead of opening an incomplete or broken match screen.

---

### Quality Scenario 6 — Next common free slot cannot be computed

**Scenario name**  
Next common free slot cannot be computed

**Quality attributes involved**  
Usability, robustness, reliability

**App status and context**  
The user opens the match schedule view to answer the Type 2 business question: “What is the next common free slot between me and my friend?”

**Changes in the context**  
The match result contains no common available slots, incomplete schedule data, or invalid time blocks.

**System reaction**  
The app does not fail silently or show an empty calendar without explanation. The `MatchScheduleViewModel` validates the match result and generates a clear insight message. If common slots exist, it displays the next upcoming free slot in the calendar view. If no common slot is found, it shows an informative message such as “No common free slots were found with this friend.” The calendar remains usable and the user receives a meaningful answer to the business question.

---

### Flutter Sprint 3 BQ:
Type 2 — What is the next common free slot between me and my friend?

This BQ is implemented in the Match Schedule feature. The app retrieves the user schedule and the selected friend schedule, loads the match result, and then computes the closest upcoming common free slot. The result is shown directly in CalendarView as an insight card.

Eventual connectivity:
Friend schedule and match schedule views use a network-falling-back-to-cache strategy. If the backend request succeeds, the result is stored in memory and SharedPreferences. If the request fails, the app tries to display the latest cached schedule/match result. If no cached data exists, the app shows a clear fallback message with a retry action.

Local storage:
SharedPreferences is used to persist serialized Horario objects as JSON strings. This allows the app to recover the last valid schedule or match result after connectivity loss or app restart.

Caching:
The Flutter app uses a two-level cache: an in-memory Map for fast repeated requests during the same session, and SharedPreferences for persistent fallback.

Concurrency:
The match feature loads the current user schedule and the selected friend schedule concurrently using Future.wait before opening the match view. This reduces waiting time and avoids sequential network calls.

Type 2 — How long does it take a user to fully build their academic schedule?

This BQ is implemented in the Home Schedule feature adding a new implementation of create subjects from Oferta de Cursos Uniandes, saving time to make the totally scehdule of the user.

Eventual connectivity:
The screen to add subjects from Oferta de Cursos Uniandes will be available only when the user have connection for a request of the backend to catch all data of each section subject. If the user doesn't have connection, the app could mention the problem of internet and said that try when the connection will successful

Local storage:
SharedPreferences is used to persist serialized Horario objects as JSON strings. This allows the app to recover the last valid schedule result after connectivity loss or app restart.

Caching:
The Flutter app uses a two-level cache: an in-memory Map for fast repeated requests during the same session, and SharedPreferences for persistent fallback.

Concurrency:
The match feature loads the current user schedule and the selected friend schedule concurrently using Future.wait before opening the match view. This reduces waiting time and avoids sequential network calls.

Type 2 — How many friends have gaps between 12–2 pm this week?

This BQ is implemented in the Friends screan. The application receives data from the pipeline and is responsible for displaying the information as a kind of filter.

Eventual connectivity:
Friend schedule and match schedule views use a network-falling-back-to-cache strategy. If the backend request succeeds, the result is stored in memory and SharedPreferences. If the request fails, the app tries to display the latest cached schedule/match result. If no cached data exists, the app shows a clear fallback message with a retry action.

Local storage:
SharedPreferences is used to persist serialized Horario objects as JSON strings. This allows the app to recover the last valid schedule or match result after connectivity loss or app restart.

Concurrency:

Future await is used to access the database and obtain the necessary information.

## 4.2 Connectivity scenarios by feature

| ID | Feature | Event description | System response | Possible antipatterns avoided | Caching + retrieving strategy | Storage type | Stored data type |
|---|---|---|---|---|---|---|---|
| EC-1 | Login / session recovery | The user opens the app without internet connection | The app reads the local session reference first; if it exists, the user context is restored locally. If it does not exist, the app routes to login and informs the user. | Blocked app, non-informative message | Cache, falling back to network | SharedPreferences | Key-value `<String, String>` |
| EC-2 | Friends screen | The user opens Friends with intermittent connectivity | Cached friends data is shown first if available; when the network succeeds, both UI and cache are updated. If it fails, the app keeps cached content and shows that the data may be outdated. | Stuck progress notification, lost content, non-informative message | Cache then network | App-private cache / serialized local snapshot | Object `<FriendsList>` |
| EC-3 | Schedule screen | The server is unavailable but the user already loaded schedule data previously | The app tries the server first to get the newest schedule. If the request fails, it shows the latest cached schedule and a notice that remote refresh was not possible. | Lost content, blocked app | Network falling back to cache | App-private cache / serialized local snapshot | Object `<Schedule>` |
| EC-4 | Create subject / persist academic data | The user tries to save a subject or academic change while offline | The app does not assume success. It keeps the current form information on screen, informs the user that the operation could not be completed because there is no connection, and allows retry after connectivity recovery. | Non-existent result notification, unclear behavior | Generic fallback | Temporary UI state + local session context | Form data / pending user input |
| EC-5 | Best route to the University | The user opens the route feature when internet or Maps loading is unavailable | The app keeps the route action visible, informs the user that navigation could not be opened because connectivity is required, and does not crash or redirect to an empty state. | Redirection without connectivity check, unclear behavior | Generic fallback | No persistent storage required | Nothing |
| EC-6 | Gap / free-time visualization | The user opens the free-gap feature when the newest schedule cannot be downloaded | The app computes the result using the latest available local schedule snapshot and informs the user if fresh data could not be synchronized. | Lost content, non-informative message | Cache, falling back to network | App-private cache / serialized local snapshot | Object `<Schedule>` |

## 4.3 Antipatterns avoided

The Sprint 3 connectivity design explicitly tries to avoid these eventual connectivity antipatterns:
- Blocked app
- Stuck progress notification
- Non-informative message
- Lost content
- Non-existent result notification
- Redirection without connectivity check
- Unclear behavior

# 5. Local storage strategy

The local storage strategy is used for data that is:
- private to the app,
- small or serialized,
- required during startup,
- or useful for offline and fallback scenarios.

## 5.1 Stored data

| Data | Storage mechanism | Why |
|---|---|---|
| `userId` / minimum session reference | SharedPreferences | Small private key-value data needed at launch |
| Cached user snapshot | SharedPreferences as serialized string | Allows local session recovery without requiring an immediate network call |
| Cached friends snapshot | App-private serialized local cache | Allows fallback content in the Friends module |
| Cached schedule snapshot | App-private serialized local cache | Allows fallback content in the Schedule and free-gap features |

## 5.2 Rationale

SharedPreferences is the chosen mechanism for small persisted key-value tuples such as identifiers and session references.  
It is also appropriate for storing a serialized private user snapshot as a String because the app needs that information during startup and in offline scenarios.

For writes to preferences, the project uses `apply()` instead of `commit()` because `apply()` persists asynchronously and avoids blocking the main thread.

# 6. Caching strategy

Sprint 3 requires at least one caching strategy per mobile app.  
For the Kotlin app, caching is documented by feature.

## 6.1 Selected strategies

### Session recovery
**Cache, falling back to network**  
The app tries local recovery first and only calls the network if local data is missing or insufficient.

### Friends screen
**Cache then network**  
Cached data is displayed first to avoid empty content. If the network request succeeds later, both the UI and the cache are updated.

### Schedule screen
**Network falling back to cache**  
The app first tries to retrieve the most recent schedule from the server. If the request fails, it shows the last cached version.

### Generic unavailable states
**Generic fallback**  
If neither cache nor network can provide useful content, the app shows an informative fallback state instead of a broken screen.
### add, see or delet a grade
**cache-first**
When starting the application, an attempt is made to load the user state from the local cache before making any calls to the server. If a valid cached version exists, it is used directly, avoiding latency and unnecessary data consumption. Every time the user makes a modification — adding a note, deleting it, or updating a goal — the new state is immediately persisted in the cache using saveInCached(), keeping the cache always up to date with the last known state
## 6.2 Data fetching strategy

The Kotlin app uses the following fetching strategies:
- **At launch time** for session-related validation and restoration.
- **Pull on user demand** for refreshable content such as friends or schedule reload.
- **On access to the screen** for modules that should first attempt fresh content but keep fallback behavior if the network fails.

The Flutter app follows multiple data-fetching strategies depending on the context and user interaction:

- On app startup, to validate and restore the user session.
- On user demand, for refreshing dynamic content such as friends lists or schedule updates.
- When accessing a screen, for modules that prioritize fetching fresh data while still providing fallback content if the network request fails.
- Background fetching, to periodically update key data without interrupting the user experience.
- Caching strategies, to reduce network calls and improve performance by storing previously retrieved data locally.
- Retry mechanisms, to handle temporary network failures and ensure data consistency.

# 7. Multi-threading strategy
In Flutter we use Future await functions to continuea the process without an interrumption of those activities. One example is the schedule. if the schedule need to reload and request to the backend, the app doesn't freeze or bug, only create a simple circle load icon but the app is free to use friends section, profile section, etc. This kind of function allows to run a process, wait for the result and do something with the answer but with possibles interaction between the waiting time. 


Lengthy operations must not block the main/UI thread because doing so may produce GUI lagging or ANRs.  
For the Kotlin app, Sprint 3 uses Kotlin coroutines as the main concurrency strategy.

## 7.1 Main principles

- UI rendering stays on the main thread.
- Network requests and local I/O are executed using coroutines.
- `viewModelScope` is used for work tied to the ViewModel lifecycle.
- `Dispatchers.IO` is used for blocking operations such as networking and disk access.
- The UI observes the result through state updates after the coroutine finishes.

## 7.2 Operations that require concurrency

| Operation | Why it should not run on the main thread | Planned strategy |
|---|---|---|
| Login and session restoration | Involves network requests and local storage access | Coroutine in `viewModelScope` |
| Loading friends and schedule data | Involves remote fetch and cache access | Coroutine with `Dispatchers.IO` |
| Reading/writing cached user data | Disk / preferences I/O | Coroutine with `Dispatchers.IO` |
| Academic calculations and repeated processing | May involve repeated computation over lists and state updates | Coroutine launched from ViewModel |
| Loading remote data before showing a screen | Prevents frozen UI and long loading on main thread | Coroutine in `viewModelScope` |

## 7.3 Rationale

This strategy keeps the UI responsive while remote and local operations are executed safely.  
It also matches the current MVVM structure of the Kotlin app, because the ViewModel is the right layer to launch asynchronous work and expose the resulting UI state.

# 8. Summary matrix: feature vs. technical strategy

| Feature | Eventual connectivity | Local storage | Caching | Multi-threading |
|---|---|---|---|---|
| Login / session recovery | Restore session locally first if there is no internet | SharedPreferences for `userId` and serialized user snapshot | Cache, falling back to network | `viewModelScope` + `Dispatchers.IO` |
| Friends screen | Keep cached content visible if the network fails | Serialized cached friends snapshot | Cache then network | `viewModelScope` + `Dispatchers.IO` |
| Schedule screen | Show cached schedule if the server is unavailable | Serialized cached schedule snapshot | Network falling back to cache | `viewModelScope` + `Dispatchers.IO` |
| Gap / free-time calculation | Use latest local schedule snapshot if remote refresh fails | Cached schedule snapshot | Cache, falling back to network | Coroutine from ViewModel |
| Best route to the University | Inform the user if navigation cannot be opened because connectivity is required | No persistent storage required | Generic fallback | Lightweight action on UI thread; external app launch only |
| Create subject / academic persistence | Preserve form state and notify retry when offline | Temporary UI state + session context | Generic fallback | `viewModelScope` + `Dispatchers.IO` |
# 9. Ethics video
link: https://youtu.be/HfXUe8Rfraw

