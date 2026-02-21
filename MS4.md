# 1. Problem and solution description

- Problem:
College students waste a lot of time and mental energy because schedules are scattered and hard to coordinate: you end up juggling screenshots, long chat threads, and constant checks of the university portal just to confirm classroom numbers, figure out when friends are actually free, or coordinate team meetings. On top of that, many students track grades and weighted percentages manually and have to calculate them every time they want to know how much they need to pass or to get certain grade, which makes it easy to miscalculate what they need and adds stress during the semester—so planning becomes slow, error-prone, and frustrating even for simple things like meeting for lunch or finding a study spot.

- Solution:
Build one mobile app that centralizes the semester: a fast schedule builder with a clean weekly view, class blocks that include the classroom number (so you don’t have to keep reopening Banner), and permission-based sharing so you can compare schedules with friends to instantly find overlapping free time and even get “friends are free now” alerts (with quiet hours). In the same place, the app includes a grades + weighted progress tracker and a “what do I need to pass?” calculator, reducing manual mistakes. As a starter extension, it can also show likely room availability and lightweight crowd check-ins for study spaces—turning messy coordination into quick, reliable planning.

# 2. Analytics persona

[Analytics persona.pdf](https://github.com/user-attachments/files/25221756/Analytics.persona.pdf)

# 3. Problems-Alternative-Solutions (PAS)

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
| 9 | People struggle to find a place to study when common spots are full. | Walk around campus hoping to find an empty space. | Study-spot finder with tags (quiet, outlets, group-friendly, etc.). |
| 10 | Classroom availability is unclear for quick study sessions. | Try doors or rely on rumors/guessing. | Starter “likely free/occupied” view + simple crowd check-ins. |
| 11 | Grade tracking is stressful and error-prone with weighted percentages. | Manually calculate grades in a notes app or spreadsheet. | Grades & weighted progress tracker that updates automatically. |
| 12 | Students miscalculate what they need to pass a course. | Do quick math before exams (often wrong). | “What do I need to pass?” calculator for a target grade (e.g., 3.0). |

# 4. Context Canvas
[ContextCanvas.pdf](https://github.com/user-attachments/files/25309720/ContextCanvas.pdf)


# 5. Business questions
| # | Type of question | Question | Persona |justification|
|---|---|---|---|---|
| 1 | Type 1 |Is the average loading time of a friend's schedule greater than our target (1ms)?|Developer| This question is type 1 because it seeks to measure the app performance, in our context (app for schedule, social and course planning) is highly relevant to load the users friends schedule |
| 2 | Type 2 |What times of day are there more students free near the university?|Student Persona| This question is type 2 because it solves the natural users main problem of finding common free time between students, the answer may be shown as a recomendation on the app |
| 3 | Type 2 |How many friends have gaps between 12–2 pm this week?|Student Persona| This question is type 2 because it is centered on the user's context and interactions with the app. The answer is presented to the student to help coordinate meetings or study sessions during shared free time |
| 4 | Type 2 |Which days show the greatest overlap in friends' days off?|Analytic Persona| This question is type 2 because it generates contextual information that can be displayed to users to improve coordination |
| 5 | Type 2 |What is my current average in subject X?|Student Persona| This question is type 2 because it provides personalized academic information directly to the student |
| 6 | Type 3 |How frecuently is being used the functionality of recording grades?|Developer| This question is type 3 because it the analyzes feature usage to support product iterative design |
| 7 | Type 3 |Does sharing insights into free time increase sales during happy hour?|Analytic Persona| This question is type 3 because it evaluates the impact of a specific feature on business sales |
| 8 | Type 3 |Does the social function (friends) generates invitations and new registrations?|Developer| This question is type 3 because it assesses the effectiveness of a feature in driving growth of users |
| 9 | Type 4 |What is the average daily number of students present per time slot (11:00–14:00, 14:00–17:00) within a 250 m radius around the university?|Analytic Persona| This question is type 4 because its main objective is to extract aggregated user data that could be valuable for third parties (e.g., nearby businesses) |
| 10 | Type 5 (*) |Does the use of shared time slots influence visits to nearby shops?| Analytic Persona| This question is type 5 because it combines objectives from type 2 and type 4. It aims to improve user experience by understanding behavior patterns while also identifying opportunities for business partnerships and monetization strategies |
# 6. VD Map
![Untitled Diagram (1)](https://github.com/user-attachments/assets/463e01bb-98c3-4446-b2b9-d993483a6c7e)

This VD Map is a representation of some internal features and expectations to the app, with question of performance, latency, response and others to achive some ideas and section in the app
