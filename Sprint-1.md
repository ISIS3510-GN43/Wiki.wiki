# 1. Problem, solution, revenue model and value proposal

- Problem:
College students waste a lot of time and mental energy because schedules are scattered and hard to coordinate: you end up juggling screenshots, long chat threads, and constant checks of the university portal just to confirm classroom numbers, figure out when friends are actually free, or coordinate team meetings. On top of that, many students track grades and weighted percentages manually and have to calculate them every time they want to know how much they need to pass or to get certain grade, which makes it easy to miscalculate what they need and adds stress during the semester—so planning becomes slow, error-prone, and frustrating even for simple things like meeting for lunch or finding a study spot.

- Solution:
Build one mobile app that centralizes the semester: a fast schedule builder with a clean weekly view, class blocks that include the classroom number (so you don’t have to keep reopening Banner), and permission-based sharing so you can compare schedules with friends to instantly find overlapping free time and even get “friends are free now” alerts (with quiet hours). In the same place, the app includes a grades + weighted progress tracker and a “what do I need to pass?” calculator, reducing manual mistakes. As a starter extension, it can also show likely room availability and lightweight crowd check-ins for study spaces—turning messy coordination into quick, reliable planning.

- Revenue Model:
The revenue model will be hybrid and scalable to maximize student adoption and capture institutional value: a freemium plan (basic schedule creator and schedule sharing with a limited number of friends) that encourages word-of-mouth marketing, and a premium subscription for students with advanced features (tracking academic progress, smart alerts, attendance history, unlimited schedule sharing with friends, and personal performance analytics). We are not starting with partnerships with universities, study halls, or businesses: in the initial phase, monetization will be direct to the user through affordable monthly/annual subscriptions and in-app purchases for specific features. We will complement this with optional microtransactions—for example, reservations managed from the app when the user requests them—and student promotions to accelerate conversion. The strategy prioritizes organic growth, optimizing the freemium-to-premium conversion, and maximizing retention through continuous value and pricing tailored to students; institutional integrations or pilot programs would only be considered after validating traction and privacy.

- Value Proposal:
The app's value proposition is to centralize and simplify students' academic lives on a single platform, reducing wasted time and the mental load associated with semester organization. It offers a clear and shareable schedule builder, instant comparison of free time with friends, and an academic progress tracking system with a "What Do I Need to Pass?" calculator, eliminating manual errors and reducing stress. By integrating planning, social coordination, and grade management into an intuitive and private experience, the app empowers students to make informed decisions, get organized faster, and focus on achieving better academic performance.

# 2. PAS struucture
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
|---|---|---|---|---|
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
| 13 | Type 5 (*) |Does the use of shared time slots influence visits to nearby shops?| Analytic Persona| This question is type 5 because it combines objectives from type 2 and type 4. It aims to improve user experience by understanding behavior patterns while also identifying opportunities for business partnerships and monetization strategies |
|14|Type 5 (*)|Do users who receive "friends available now" alerts spend more time on the app and generate more activity in areas near the campus, thus increasing the potential for revenue from local promotions?|Analytic Persona|This question is a Type 5 question because it combines: Type 1, which focuses on measuring time spent in the app, events, and notification performance; Type 3, which evaluates the functionality of social alerts; and Type 4, which analyzes user behavior to motivate third parties to run promotions.|

# 7. VD Map

# 8. Functional scenarios

# 9. Quality scenarios

# 10. Viva Voce

# Ethics video
