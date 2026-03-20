# Sprint 2
* Samuel Rodriguez
* Nicolas Gonzalez
* José Rojas
* Andres Betancourth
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
### Description 
App
The Worqee Kotlin Android app is the single source of telemetry data. It generates three types of events: user interaction events (screen views, button clicks, feature usage), crash reports triggered by unhandled exceptions, and performance data such as network request times and screen rendering durations.
Telemetry
Three Firebase services collect the data from the app:

Firebase Analytics captures user behavior events and session data.
Firebase Crashlytics captures crash reports and non-fatal errors in real time.
Firebase Performance Monitoring captures network call durations, app startup time, and custom performance traces.

Infrastructure
All telemetry data flows into the Firebase Console, which acts as the central data infrastructure. It aggregates events from Analytics, Crashlytics, and Performance Monitoring into a unified platform accessible to the development team.
Data Visualization
The Firebase Dashboard provides built-in visualization tools for all collected data. It displays user retention charts, crash-free user rates, and performance benchmarks without requiring any additional setup or external tools.
Interaction between components
The Worqee app sends events, crashes, and performance metrics simultaneously and independently to each Firebase service using the Firebase SDK. Each service processes its data and forwards it to the Firebase Console, where the team can access the Firebase Dashboard to analyze trends, identify issues, and monitor app health in real time.
Rationale behind decisions
Firebase's free Spark plan provides Analytics, Crashlytics, and Performance Monitoring at no cost, making it the ideal choice for a university-scale project. Unlike alternatives such as BigQuery and Looker, which require additional configuration and incur costs, the Firebase Dashboard offers sufficient insight out of the box. This decision minimizes infrastructure complexity while still enabling data-driven decisions about app performance and user behavior.
# 3. Architectural design
## Context Diagram 
Rationale: 
## Class Diagram 
Rationale:
## Components Diagram
Rationale: 
##Deplyment Diagram 
Rationale: 

# 4. List of implemented features
## Kotlin:
feature | description | numeral related
-- | -- | --
Send my location with GPS sensor to an email | Uses the phone GPS sensor to get the user’s current location and send it by email. | a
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

