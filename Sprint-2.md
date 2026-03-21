# Sprint 2
* Samuel Rodriguez
* Nicolas Gonzalez
* José Rojas
* Andres  Betancourth
* David Quiroga
* Samuel Escobar

# 1.Business questions
| # | Type of question | Question | Persona |justification|
|----|---|---|---|---|
| 1 | Type 1 |Is the average loading time of a friend's schedule greater than our target (1ms)?|Developer| This question is type 1 because it seeks to measure the app performance, in our context (app for schedule, social and course planning) is highly relevant to load the users friends schedule |
|2|Type 1|Does the average calculation time of the function “what do I need to pass?” exceed our target (100 ms)?|Developer|It's type 1 because it's internal and operational, meaning it measures technical behavior that's only relevant to the development team. It doesn't require external data or provide direct value to the end user as product information; its purpose is to detect performance and quality issues.|
| 3 | Type 2 |What times of day are there more students free near the university?|Student Persona| This question is type 2 because it solves the natural users main problem of finding common free time between students, the answer may be shown as a recomendation on the app |
| 4 | Type 2 |How many friends have gaps between 12–2 pm this week?|Student Persona| This question is type 2 because it is centered on the user's context and interactions with the app. The answer is presented to the student to help coordinate meetings or study sessions during shared free time |
| 5 | Type 2 |Which days show the greatest overlap in friends' days off?|Analytic Persona| This question is type 2 because it generates contextual information that can be displayed to users to improve coordination |
| 6 | Type 2 |What is my current average in subject X?|Student Persona| This question is type 2 because it provides personalized academic information directly to the student |
| 7 | Type 3 |How frecuently is being used the functionality of recording grades?|Developer| This question is type 3 because it the analyzes feature usage to support product iterative design |
| 8 | Type 3 |Does sharing insights into free time increase sales during happy hour?|Analytic Persona| This question is type 3 because it evaluates the impact of a specific feature on business sales |
| 9 | Type 3 |Does the social function (friends) generates invitations and new registrations?|Developer| This question is type 3 because it assesses the effectiveness of a feature in driving growth of users |
|10|Type 3|Do users who reach the friend limit on the freemium plan convert to premium at a significantly higher rate, and would adjusting that limit increase virality?|Developer|This question is type 3 since it is directly linked to the freemium policy (friends limit) and can indicate whether the limit is an effective lever for viral conversion or if it is hindering adoption.|
| 11 | Type 4 |What is the average daily number of students present per time slot (11:00–14:00, 14:00–17:00) within a 250 m radius around the university?|Analytic Persona| This question is type 4 because its main objective is to extract aggregated user data that could be valuable for third parties (e.g., nearby businesses) |
|12|Type 4|What is the weekly and monthly variation in student concentration by time slot (11:00–14:00, 14:00–17:00) around the university, and how does this correlate with midterm or final weeks?|Analytic Persona|This question is type 4 because it uses aggregated internal data on student presence and availability, combined with academic calendar patterns, to generate insights into demand peaks.|
| 13 | Type 5 (*) |Does the use of shared time slots influence visits to nearby shops?| Analytic Persona| This question is type 5 because it combines objectives from type 2 and type 4. It aims to improve user experience by understanding behavior patterns while also identifying opportunities for business partnerships and monetization strategies. |
|14|Type 5 (*)|Do users who receive "friends available now" alerts spend more time on the app and generate more activity in areas near the campus, thus increasing the potential for revenue from local promotions?|Analytic Persona|This question is a Type 5 question because it combines: Type 1, which focuses on measuring time spent in the app, events, and notification performance; Type 3, which evaluates the functionality of social alerts; and Type 4, which analyzes user behavior to motivate third parties to run promotions.|
# 2. Analytics pipeline
![WhatsApp Image 2026-03-20 at 3 08 24 PM](https://github.com/user-attachments/assets/2f60649e-e6e2-425c-9845-d253343cf463)

### Description
 
#### App
The Worqee Kotlin Android app is the single source of telemetry data. It generates three types of events: user interaction events (screen views, button clicks, feature usage), crash reports triggered by unhandled exceptions, and performance data such as network request times and screen rendering durations.
 
#### Telemetry
Three Firebase services collect the data from the app:
- **Firebase Analytics** captures user behavior events and session data.
- **Firebase Crashlytics** captures crash reports and non-fatal errors in real time.
- **Firebase Performance Monitoring** captures network call durations, app startup time, and custom performance traces.
 
#### Infrastructure
All telemetry data flows into the **Firebase Console**, which acts as the central data infrastructure. It aggregates events from Analytics, Crashlytics, and Performance Monitoring into a unified platform accessible to the development team.
 
#### Data Visualization
The **Firebase Dashboard** provides built-in visualization tools for all collected data. It displays user retention charts, crash-free user rates, and performance benchmarks without requiring any additional setup or external tools.
 
### Interaction between components
The Worqee app sends events, crashes, and performance metrics simultaneously and independently to each Firebase service using the Firebase SDK. Each service processes its data and forwards it to the Firebase Console, where the team can access the Firebase Dashboard to analyze trends, identify issues, and monitor app health in real time.
 
### Rationale behind decisions
Firebase's free Spark plan provides Analytics, Crashlytics, and Performance Monitoring at no cost, making it the ideal choice for a university-scale project. Unlike alternatives such as BigQuery and Looker, which require additional configuration and incur costs, the Firebase Dashboard offers sufficient insight out of the box. This decision minimizes infrastructure complexity while still enabling data-driven decisions about app performance and user behavior.

# 3. Architectural design
## Context Diagram
![WhatsApp Image 2026-03-20 at 3 08 24 PM (1)](https://github.com/user-attachments/assets/bb726e76-4d8e-4c4e-a99f-a45d8b62bbbe)


### Description
 
#### Actors
Three actors interact with the Worqee system:
- **Developer** — builds, tests, and releases both the Kotlin and Flutter versions of the app.
- **End User** — uses the app to manage their university schedule, grades, and social features.
- **Data Analyst** — consumes analytics insights from the Firebase Dashboard to understand user behavior and app performance.
 
#### Mobile Applications
The system consists of two mobile apps sharing the same backend:
- **Worqee Kotlin App (Android)** — handles Schedule, Grades, Friends, and Login features.
- **Worqee Flutter App** — developed by a separate team, sharing the same Firebase and REST backend.
 
#### External Systems
The system integrates with the following external services:
- **Firebase Auth** — handles user authentication and registration.
- **Firebase Firestore** — stores and retrieves user data, schedules, and grades.
- **Firebase Storage** — stores user profile photos.
- **Backend REST (Spring Boot)** — handles business logic and serves as the main API.
- **Google Maps** — provides location services for the Friends map feature.
- **Firebase Analytics / Crashlytics / Performance** — collects telemetry data.
 
### Interaction between components
End users interact with either the Kotlin or Flutter app. Both apps communicate with Firebase Auth for login, Firestore for data persistence, and the Spring Boot REST API for business logic. The Kotlin app additionally integrates with Google Maps for location features. All apps send telemetry events to Firebase Analytics, Crashlytics, and Performance Monitoring. Data analysts access insights through the Firebase Dashboard.
 
### Rationale behind decisions
Sharing Firebase and the REST backend between the Kotlin and Flutter teams allows both teams to work in parallel without duplicating infrastructure. Firebase was chosen as the primary data layer because it provides real-time sync, offline support, and authentication out of the box. The Spring Boot backend handles business logic that requires server-side processing, keeping the mobile apps thin and focused on presentation.
 
---
 
## Class Diagram
 
![WhatsApp Image 2026-03-20 at 3 08 24 PM (2)](https://github.com/user-attachments/assets/aff2e034-416e-43e5-9127-9db91c17d609)

### Description
 
#### Domain Models
The core domain of Worqee is built around five main entities:
- **Usuario** — represents the logged-in user. Implemented as a Singleton to ensure a single source of truth across all screens. Contains personal information, friend lists, and a collection of schedules.
- **Horario** — represents a university schedule. A user can have multiple schedules, but only one is active at a time. Contains a list of subjects.
- **Materia** — represents a university subject. Contains scheduling information (days, hours, classroom), grade information, and a target grade objective.
- **Nota** — represents an individual grade entry within a subject. Contains the grade value, weight percentage, and an optional title.
- **Dia** — an enum representing the days of the week, used to map subjects to their scheduled days.
 
#### Data Access Layer
Three classes handle data access:
- **UsuarioRepository** — the single point of access for all user-related data operations. Coordinates between network and local storage.
- **RetrofitClient** — a Singleton that provides the configured Retrofit HTTP client for REST API calls.
- **LocalStorageManager** — a Singleton that handles local caching of user data using SharedPreferences and Gson serialization.
 
### Interaction between components
`Usuario` aggregates `Horario` objects, each of which aggregates `Materia` objects, which in turn aggregate `Nota` objects and reference `Dia` enum values. The `UsuarioRepository` reads and writes `Usuario` objects through `RetrofitClient` for remote data and `LocalStorageManager` for local cache.
 
### Rationale behind decisions
The Singleton pattern for `Usuario` ensures consistent state across all ViewModels and screens without passing data through navigation arguments. The Repository pattern decouples the data source from the business logic, making it easy to add new data sources or switch between local and remote data without changing the ViewModels. The DTO pattern (toJson/fromJson) allows clean serialization and deserialization of domain objects for both the REST API and local storage.
 
---
 
## Components Diagram
![WhatsApp Image 2026-03-20 at 3 08 24 PM (3)](https://github.com/user-attachments/assets/2e5e8fea-4d93-428c-8e4b-118281995343)
 
### Description
 
#### UI Layer
The presentation layer consists of four main Composable screens built with Jetpack Compose:
- **LoginScreen** — handles user authentication and registration, including email/password login and new account creation with Firebase Auth.
- **ScheduleScreen** — displays the user's active schedule in daily and weekly views, with logout functionality.
- **GradesScreen** — displays subjects with progress bars and calculates the grade needed to pass each subject (Business Question feature).
- **FriendsScreen** — displays the user's friend list with availability status, common free time finder, and location map integration.
 
#### ViewModel Layer
Each screen has a corresponding ViewModel following the MVVM pattern:
- **LoginViewModel** — manages authentication state and communicates with Firebase Auth and UsuarioRepository.
- **ScheduleViewModel** — loads and filters schedule data from the logged-in user.
- **GradesViewModel** — manages grade data and implements the business question calculation with performance measurement.
- **FriendsViewModel** — loads friend data, calculates common free time, and builds the Google Maps URL for location sharing.
 
#### Repository Layer
**UsuarioRepository** is the single data access point for all ViewModels. It abstracts the complexity of choosing between local cache and remote data, handles error management, and ensures the Usuario singleton is always up to date.
 
#### Network Layer
**RetrofitClient** provides a configured HTTP client using OkHttp with logging. **ApiService** defines the REST endpoints for login, registration, user retrieval, and friend listing.
 
#### Storage Layer
**LocalStorageManager** provides local persistence using SharedPreferences and Gson serialization, enabling offline access to user data between app sessions.
 
### Interaction between components
Each screen observes state from its ViewModel using `StateFlow` and Compose's `collectAsStateWithLifecycle`. ViewModels call the UsuarioRepository for data operations. The Repository decides whether to fetch from the network via RetrofitClient or from local cache via LocalStorageManager. Firebase Auth is called directly from LoginViewModel for authentication operations.
 
### Rationale behind decisions
MVVM was chosen as it is Android's recommended architecture pattern and cleanly separates UI from business logic. Using `StateFlow` for state management ensures that the UI always reflects the latest data reactively. The Repository pattern adds a layer of abstraction that enables seamless offline support — if the network is unavailable, the app falls back to the local cache without any changes in the ViewModel or UI layer.
 
---
 
## Deployment Diagram
![WhatsApp Image 2026-03-20 at 3 08 24 PM (4)](https://github.com/user-attachments/assets/febfc1b3-ef6f-422c-ba4d-24b0f764442d)

 
### Description
 
#### User Devices
Both mobile applications run on Android devices:
- **Worqee Kotlin App** — the native Android app developed by the Kotlin team.
- **Worqee Flutter App** — the cross-platform app developed by the Flutter team, sharing the same backend infrastructure.
 
#### Firebase Cloud
All Firebase services are hosted and managed by Google:
- **Firebase Auth** — manages user identity and authentication tokens.
- **Firebase Firestore** — NoSQL database storing user profiles, schedules, grades, and friend relationships.
- **Firebase Storage** — stores user profile photos uploaded during registration.
- **Firebase Analytics** — collects and processes user behavior events.
- **Firebase Crashlytics** — collects and processes crash reports in real time.
 
#### Backend Server
- **Spring Boot REST API** — deployed on a cloud server at `worqee.aidavidquiroga.online`. Handles business logic including user registration, schedule management, and friend relationships. Communicates with Firestore for data persistence.
 
#### External Services
- **Google Maps API** — consumed by the Kotlin app to display friend locations on a map in the Friends screen.
 
### Interaction between components
Both mobile apps communicate with Firebase Auth for login and token management. All data reads and writes go through either Firestore directly or the Spring Boot REST API, which in turn reads and writes to Firestore. Profile photos are uploaded directly from the mobile apps to Firebase Storage. The Kotlin app sends location data and reads friend locations through Firestore. Telemetry data is sent directly from both apps to Firebase Analytics and Crashlytics.
 
### Rationale behind decisions
Using Firebase Cloud for authentication, storage, and telemetry eliminates the need to manage infrastructure for these critical services, reducing operational complexity and cost. The Spring Boot backend handles business logic that requires server-side processing, while keeping the mobile apps focused on presentation. Sharing the same Firebase project and REST backend between the Kotlin and Flutter teams ensures data consistency and avoids duplication of infrastructure. This deployment strategy allows individual components to scale independently as the user base grows.

# 4. List of implemented features
## Kotlin:
feature | description | numeral related
-- | -- | --
Best route to the University| Retrieves the user's current location via the device GPS and provides a one-tap button to open Google Maps with a walking route to the university. | a
Button that shows the gap | Displays the available gap/free time in the schedule when the user presses a button. | b
Shows if friends are free or busy | Indicates whether friends are available or occupied based on their schedule context. | c
Risk alert | Provides an intelligent alert based on a detected risky situation or condition. | d
User password login screen | Allows user authentication through a login screen with password. | e
Create subject and load into a database | Lets the user create a subject and store it in a database through backend/external service connection. | f

## Flutter:
feature | description | numeral related
-- | -- | --
Send my location with GPS sensor to an email | Uses the phone GPS sensor to obtain the current location and send it by email. | a
Shows match button for each friend to see free gaps of friends schedule for day | Lets the user check each friend’s free gaps for the day through a match button. | b
Shows if friends are free or busy | Displays whether friends are free or busy according to their current schedule context. | c
Common free time finder & conflict detection | Smart feature that finds shared free time and detects schedule conflicts automatically. | d
User password login screen | Enables user authentication with username/password login. | e
Create a friend and load into a database | Allows creating a friend record and saving it into a database using backend/external services. | f

# 5. Ethics Video

https://youtu.be/ciE-uSw1u9c

# 6. BQ implemented
## Kotlin:
- What times of day are there more students free near the university?
- What is my current average in my X subject?
- Does the average calculation time of the function “what do I need to pass?” exceed our target (100 ms)?
## Flutter:
- Which days show the greatest overlap in friends days off?
- Is the average loading time of a friend's schedule greater than our target (1ms)?
- Does the social function (friends) generates invitations and new registrations?


# 7. Patterns implemented
## Architectural Patterns
### MVVM (3 times)
The projects follows the MVVM (Model-View-ViewModel) pattern throughout its screens. Each screen (such as FriendsScreen and SubjectGradesScreen in Kotlin app) acts as the View, built entirely with Jetpack Compose, and is responsible only for rendering UI and forwarding user interactions. The ViewModel (FriendsViewModel, SubjectGradesViewModel) holds all business logic and exposes state via StateFlow objects that the View observes using collectAsStateWithLifecycle() — ensuring the UI always reflects the latest data without the View knowing how it was obtained. The Model layer consists of data classes like Materia, Nota, and Usuario, along with repositories (UsuarioRepository) that handle data fetching and caching, keeping the ViewModel free from direct data-source dependencies.

The Flutter app enforces a clear MVVM separation across all its features. On the View files, screens like FriendsScreen and FriendDetailScreen are built using Flutter's widget as presentation layers, they instantiate their corresponding ViewModel, listen for state changes, and rebuild only when notified, with no awareness of where data comes from. ViewModels such as FriendsViewModel and FriendScheduleViewModel extend ChangeNotifier and serve as the single source of truth for UI state, they manage flags like isLoading and errorMessage, execute business logic, and call notifyListeners() to push updates to the View. Shared behavior is abstracted into ScheduleViewModel, a base class that defines the contract all schedule-related ViewModels must follow. The Model layer is composed of plain data classes (Materia, Horario, Usuario) and dedicated repositories (FriendsRepository, FriendScheduleRepository, ScheduleRepository) that encapsulate all communication with the backend API, so ViewModels never deal with HTTP requests or JSON parsing directly.


### Style: Client-Server
The app acts as a pure client, where the Android application is responsible for presenting data and capturing user input, while all persistent data — such as user schedules, friends lists, and grades — lives on the server. The UsuarioRepository acts as the bridge between both sides, and a local caching mechanism is used to reduce unnecessary server calls and keep the experience responsive even with intermittent connectivity.

## Design Patterns
### Observer
With `MutableStateFlow` and `StateFlow`, the UI is notified when the state changes. When a note is added or the goal is updated, the ViewModel modifies `_materiaState`, `_estáEnRiesgo`, and `_porcentajeAgregado`, and Compose automatically redraws the screen thanks to `collectAsState()`.

### Factory
`SubjectGradesViewModelFactory` creates the `SubjectGradesViewModel`, receiving a Subject as a parameter. This pattern separates the creation of the ViewModel from its use, and also solves the problem of passing dependencies or specific input data to the ViewModel when the screen opens.

### Repository
The Repository pattern is implemented in `UsuarioRepository` as a Kotlin object, centralizing all user data access logic in a single location. It acts as an intermediary between the app's upper layers and the data sources, which in this case are two: the remote API (via `RetrofitClient`) and local storage (via `LocalStorageManager`). It exposes operations such as `login()`, `register()`, `cargarSingletonUsuario()`, and `getAmigos()` for remote access, and `guardarEnCaché()`, `cargarDelCaché()`, and `limpiaCaché()` for local persistence, allowing ViewModels to consume data without knowing its origin or the underlying network logic.

### Singleton
The Singleton pattern is applied to the User class on Kotlin platforms to ensure that there is only one authenticated user instance throughout the app session. This avoids redundant reads to Firestore and ensures a single source of truth for the user across all screens of the application.

### Service Adapter
The Service Adapter pattern is implemented in the ApiService interface, which acts as an adapter between the app's business logic and the backend's REST API. Using Retrofit annotations (@GET, @POST, @Path, @Body), it translates idiomatic Kotlin calls into concrete HTTP requests, completely abstracting the protocol details: the base URL is centralized in Config.kt, and Retrofit handles serialization/deserialization. This way, upper layers like UserRepository can consume methods such as login(), register(), or getFriends() without knowing anything about HTTP.

### Strategy
The strategy pattern was implemented on the Flutter platform for the views that display the schedule. This is because there are three views that display a schedule (Custom Schedule, Friend's Schedule, and Match Function Schedule), and the only things that change are the schedule data and some buttons. Therefore, an abstract interface was created in the ViewModel class, from which the different views were derived depending on the schedule being displayed.
