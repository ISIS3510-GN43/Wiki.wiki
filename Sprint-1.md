# Sprint 1
* Samuel Rodriguez
* Nicolas Gonzalez
* José Rojas
* Andres Betancourth
* David Quiroga
* Samuel Escobar

# 1. Problem, solution, revenue model and value proposal

- Problem:
College students waste a lot of time and mental energy because schedules are scattered and hard to coordinate: you end up juggling screenshots, long chat threads, and constant checks of the university portal just to confirm classroom numbers, figure out when friends are actually free, or coordinate team meetings. On top of that, many students track grades and weighted percentages manually and have to calculate them every time they want to know how much they need to pass or to get certain grade, which makes it easy to miscalculate what they need and adds stress during the semester—so planning becomes slow, error-prone, and frustrating even for simple things like meeting for lunch or finding a study spot .

- Solution:
Build one mobile app that centralizes the semester: a fast schedule builder with a clean weekly view, class blocks that include the classroom number (so you don’t have to keep reopening Banner), and permission-based sharing so you can compare schedules with friends to instantly find overlapping free time and even get “friends are free now” alerts (with quiet hours). In the same place, the app includes a grades + weighted progress tracker and a “what do I need to pass?” calculator, reducing manual mistakes. As a starter extension, it can also show likely room availability and lightweight crowd check-ins for study spaces—turning messy coordination into quick, reliable planning.

- Revenue Model:
The revenue model will be hybrid and scalable to maximize student adoption and capture institutional value: a freemium plan (basic schedule creator and schedule sharing with a limited number of friends) that encourages word-of-mouth marketing, and a premium subscription for students with advanced features (tracking academic progress, smart alerts, attendance history, unlimited schedule sharing with friends, and personal performance analytics). We are not starting with partnerships with universities, study halls, or businesses: in the initial phase, monetization will be direct to the user through affordable monthly/annual subscriptions and in-app purchases for specific features. We will complement this with optional microtransactions—for example, reservations managed from the app when the user requests them—and student promotions to accelerate conversion. The strategy prioritizes organic growth, optimizing the freemium-to-premium conversion, and maximizing retention through continuous value and pricing tailored to students; institutional integrations or pilot programs would only be considered after validating traction and privacy.

- Value Proposal:
The app's value proposition is to centralize and simplify students' academic lives on a single platform, reducing wasted time and the mental load associated with semester organization. It offers a clear and shareable schedule builder, instant comparison of free time with friends, and an academic progress tracking system with a "What Do I Need to Pass?" calculator, eliminating manual errors and reducing stress. By integrating planning, social coordination, and grade management into an intuitive and private experience, the app empowers students to make informed decisions, get organized faster, and focus on achieving better academic performance.

# 2. PAS structure
| # | Problem (need/pain) | Alternatives (what they do today) | Solution (how the app fixes it) |
|---|---|---|---|
| 1 | Scheduling feels chaotic because everything is scattered. | Keep info in multiple places (notes, calendars, screenshots). | One centralized semester dashboard (schedule + classes + notes). |
| 2 | Building a semester schedule takes too long and is easy to mess up. | Manually copy times from the portal into notes/calendar. | Fast schedule builder with quick add/edit for days, times, subjects. |
| 3 | Students forget classroom numbers and waste time checking the portal. | Open the university portal repeatedly before/after every class. | Classroom number shown inside each class block (always visible). |
| 4 | It’s hard to know when friends are actually free. | Ask in group chats and wait for replies. | Friend schedule sharing (free/busy or full details with permissions). |
| 5 | Finding overlapping free time with 2+ friends is slow. | Compare screenshots side-by-side and “guess” a time. | Common free-time finder that highlights shared gaps instantly. |
| 6 | Meeting planning becomes endless back-and-forth. | Long message threads (“now?” “in class” “later”). | Quick meetup planner + one-tap time suggestions based on overlaps. |
| 7 | Team/project meetings are painful to coordinate. | Use polls, spreadsheets, or random proposals until it works. | “Project mode” that ranks best slots that fit the most people. |
| 8 | Students miss opportunities to meet because they don’t notice gaps. | Only realize they’re free after the moment passes. | “Friends are free now” alerts + quiet hours to avoid spam. |
| 9  | People struggle to find a place to study when common spots are full. | Walk around campus hoping to find an empty space. | Study-spot finder with tags (quiet, outlets, group-friendly, etc.). |
| 10 | Classroom availability is unclear for quick study sessions. | Try doors or rely on rumors/guessing. | Starter “likely free/occupied” view + simple crowd check-ins. |
| 11 | Grade tracking is stressful and error-prone with weighted percentages. | Manually calculate grades in a notes app or spreadsheet. | Grades & weighted progress tracker that updates automatically. |
| 12 | Students miscalculate what they need to pass a course. | Do quick math before exams (often wrong). | “What do I need to pass?” calculator for a target grade (e.g., 3.0). |
# 3. Context Canvas
[ContextCanvas.pdf](https://github.com/user-attachments/files/25402575/ContextCanvas.pdf)
# 4. Personas

### 4.a Prospective personas
- [Persona.1.pdf](https://github.com/user-attachments/files/25402581/Persona.1.1.pdf)

- [Persona.2.pdf](https://github.com/user-attachments/files/25402596/Persona.2.1.pdf)

- [Persona.3.pdf](https://github.com/user-attachments/files/25402606/Persona.3.pdf)



### 4.b Analytics personas
- [Analytics.persona.pdf](https://github.com/user-attachments/files/25402609/Analytics.persona.1.pdf)

# 5. Empathy maps
- [empathy map 1.pdf](https://github.com/user-attachments/files/25018807/empathy.map.1.pdf)
- [empathy map 2.pdf](https://github.com/user-attachments/files/25059560/Empathy.map.Template_2026-02-04_00-49-18.pdf)
- [Empathy Map 3.pdf](https://github.com/user-attachments/files/25062085/Empathy.map.Template_2026-02-04_04-24-13.pdf)
- [Empathy map 4.pdf](https://github.com/user-attachments/files/25062215/Empathy.map.4.pdf)
- [Empathy map 5.pdf](https://github.com/user-attachments/files/25109182/Empathy.map.pdf)


- 3.6 (The one that we did in class) - [Empathy map 6.pdf](https://github.com/user-attachments/files/25141488/Empathy.map.6.pdf)
# 6. Business questions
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

# 7. VD Map

<img width=100% height=50% alt="VDact drawio" src="https://github.com/user-attachments/assets/5dde1fbf-2331-4b78-a3d6-4c9a10554629" />

In the VD Map, raw data is transformed into comparable metrics through cleaning and standardization, aggregation by user-day-feature, and derived variables. Grades are normalized and aggregated by subject to calculate the average. Schedules are converted to intervals and cross-referenced with friends' schedules to identify free time slots, which are then grouped by time slots to reveal patterns. Performance is summarized in statistics per screen or feature for KPIs. Location is filtered by geofence and grouped by time periods to estimate concentration near the campus and associate it with visits to partner businesses in impact reports.
The VD map was a complement of the last VD Map adding more type questions to complete all the performance.

# 8. Functional scenarios

| # | Persona action | System reaction | Execution context (runtime) |
|---:|---|---|---|
| 1 | **Laura** just started the semester. She creates her schedule fast by adding 5 classes (days + start/end time) and **enters classroom numbers** once. | App builds a clean **weekly view** with color-coded blocks, saves the schedule, and shows “Classroom saved” on each block. | On campus, between classes. **App state:** `schedule_v1`, cached weekly layout generated. |
| 2 | **David** realizes a professor changed the classroom for one course. He edits the block and updates the room number. | App updates the block immediately, keeps history (“Room changed from 205 → 301”), and optionally prompts: “Notify shared friends?” | Walking to class. **App state:** `edit_mode=true`, `shared_with=3 friends`. |
| 3 | **Sofía** wants to stop opening the university portal for room info. She taps a class block to see details and directions. | App shows class details (room, building, notes) and a “Get there” button (maps deeplink). | Rushing across campus. **App state:** `next_class_in=10min`, “focus mode” UI. |
| 4 | **Juan** (commuter) has limited signal on the bus. He adds a new lab section and saves. | App saves locally, marks it “Pending sync,” and still updates the weekly view. | Bus ride, unstable internet. **App state:** `offline_queue=1`, local DB write succeeds. |
| 5 | **Camila** wants to coordinate lunch. She sends a **permission-based share request** to two friends (only “free/busy,” no class names). | App sends requests, and once accepted, shows a **schedule overlap** view for the three of them. | Noon. **App state:** `share_scope=free_busy_only`, `pending_invites=2`. |
| 6 | **Tomás** turns on “Friends are free now” alerts but sets **quiet hours** (11 PM–7 AM). | App schedules alerts with quiet hours respected and explains: “We’ll only notify you outside quiet hours.” | Night, dorm. **App state:** `alerts_enabled=true`, `quiet_hours=23:00–07:00`. |
| 7 | **Andrés** opens the “Compare” tab and filters by “Study buddies” group. He wants the next 60 minutes where 4 people overlap. | App computes overlaps, highlights the **best meeting window**, and offers “Create plan” with 1 tap. | Library. **App state:** `group_size=4`, overlap algorithm executed. |
| 8 | **Valeria** starts tracking grades. She creates a course, sets weighted categories (Quizzes 20%, Midterm 30%, Final 50%), and enters 2 quiz scores. | App calculates current weighted progress, shows what’s missing, and displays a confidence-safe message (e.g., “Current grade based on 20% completed”). | At home. **App state:** `weights_valid=true` (sums to 100). |
| 9 | **Miguel** is stressed and taps “What do I need to pass?” He sets target grade 3.0/5.0 (or 70/100) and enters remaining components. | App computes required scores for remaining items, warns if impossible (e.g., “Even with 100% you’d reach 68”), and suggests next steps (office hours, extra credit if applicable). | After receiving a midterm grade. **App state:** `target_grade_set`, constraints validated. |
| 10 | **Ana** wants a quick “semester snapshot”: today’s classes + current grades + next free block. | App shows a single screen: today timeline, grade progress per course, and “Next free time: 2:00–3:30.” | Morning routine. **App state:** `today_view_cached`, fast render path. |
| 11 | **Daniel** tries “Study spaces” to find a quiet spot. He checks crowd levels from lightweight **check-ins** and taps “Likely available now.” | App lists nearby spaces with crowd indicators + confidence labels (“Likely available / Uncertain”), and offers navigation. | On campus, needs a seat fast. **App state:** `recent_checkins_loaded`, inference uses last 30–60 min. |
| 12 | **Laura** hits a free-tier limit (e.g., only 3 friends for schedule comparison) and wants unlimited sharing + advanced analytics. | App shows a clear upgrade screen, explains what’s locked, and after purchase unlocks features instantly across devices. | End of week planning. **App state:** `plan=free`, paywall triggered by friend-limit. |


# 9. Quality  scenarios

| # | Scenario | Quality attribute(s) | App status & context | Change in context (stimulus) | System reaction (response) |
|---:|---|---|---|---|---|
| 1 | Secure Login on Shared Device | Security / Privacy | User logs in on a friend’s phone. | Wrong password entered 3 times. | Lock account for 5 minutes; require extra verification before further attempts; never expose schedule/grades on lock screen. |
| 2 | Weekly View Opens Fast | Performance / GUI responsiveness | User has 7–9 class blocks per week. | User opens the app in a hurry. | Weekly view renders in **< 1s** (cached layout + incremental loading). |
| 3 | Offline Schedule Edit | Availability / Reliability | User is in transit with no internet. | Adds/edits a class block and saves. | Save locally in **< 1s**, mark “Pending sync,” auto-sync when online returns (no user action needed). |
| 4 | Notifications Respect Quiet Hours | Usability / Reliability | Alerts enabled + quiet hours configured. | Friend becomes free at 1 AM. | **Do not** send alert during quiet hours; queue a summary for next allowed time (optional). |
| 5 | Overlap Computation at Scale | Scalability / Performance | User compares schedules with many friends. | User selects a group of **20+** friends. | Compute overlaps in **< 2s** using efficient local prefilters + server-side assist if needed. |
| 6 | Privacy-Preserving Sharing | Security / Privacy | User shares only free/busy scope. | Another user tries to infer class names/rooms from shared view. | Enforce scope: show only availability blocks; block room/name access; log access attempts for user audit. |
| 7 | Grade Calculator Correctness | Reliability | Course has weights + multiple components. | User edits weights + adds grades rapidly. | Always maintain weight validity (sum=100 or explicitly show error); calculations are deterministic and consistent across devices. |
| 8 | Sync Conflict Resolution | Reliability | Same account logged on phone + tablet. | Both devices edit the schedule before syncing. | Resolve conflicts predictably (e.g., last-write-wins + merge non-overlapping fields); never duplicate blocks. |
| 9 | Low Battery Mode | Performance / Efficiency | Background alerts enabled. | Battery drops below 10%. | Reduce background frequency; pause non-critical sync; keep core functions usable and transparent (“Low power mode”). |
| 10 | Accessibility for Schedule Blocks | Accessibility / Usability | User uses screen reader / color blindness. | Opens weekly view + compare view. | Provide high-contrast option, non-color encoding (patterns/labels), full screen-reader labels for each block. |
| 11 | Internationalization & Time Rules | Internationalization / Reliability | Exchange student changes locale. | Switches language + 24h time + week start day. | UI updates instantly; time calculations remain correct; all dates/times shown in consistent locale rules. |
| 12 | Backend Downtime Graceful Degradation | Resilience / Availability | Planned maintenance or outage. | User opens app and tries overlap/alerts. | Show “Limited mode” banner; schedule + grades still work offline; disable only server-dependent features with clear messaging. |


# 10. Viva Voce

- “live sessions” with the lecturers. Each student decides what competencies want to demonstrate, with the purpose of earning points.

# 11. Ethics video
https://youtu.be/HaouEhPp9pc

