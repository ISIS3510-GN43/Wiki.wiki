# 1. Brainstorming process

## Possible features of the app

We started by collecting ideas from a quick group chat about everyday campus frustrations, then narrowed the discussion to features for a single concept: a schedule app that helps you actually meet friends, avoid Banner hassles, and keep everything in one place. During the brainstorm we wrote down every suggestion without filtering things like matching free time with friends, alerts when someone is available, showing classroom numbers and even room availability for study spots, plus a simple grades tracker to calculate what you need to pass. Only after capturing all ideas did we move on to prioritizing what would make it into the first version.

1. **Fast Schedule Builder**: create your semester schedule quickly (days, times, subjects).
2. **Clean Weekly Timetable View**: a “pretty” schedule that’s easy to read and scroll.
3. **Friend Schedule Labeling**: save friends’ schedules with clear ownership (no more mystery screenshots).
4. **Permission-Based Sharing**: share **free/busy only**, or full details by time windows or friend groups.
5. **Common Free-Time Finder (2+ friends)**: instantly find overlapping gaps to meet.
6. **“Friends Are Free Now” Alerts**: notifications when selected friends have free time (with quiet hours).
7. **Quick Meetup Planner**: one-tap suggestions like lunch, coffee, or a short study session.
8. **Study Buddy Matching**: use schedule overlaps to find classmates/friends available to study.
9. **Group Availability (Project Mode)**: suggest top time slots that fit the most people in a team.
10. **Room Number Inside Each Class Block**: include the classroom number so you don’t open Banner constantly.
11. **Study Spot Finder (Campus)**: when the library is full, suggest alternative places to study.
12. **Classroom Availability View (Starter Version)**: show “likely free/occupied” based on schedules + signals.
13. **Crowd Check-In for Rooms**: simple taps: “free / occupied / full / seats available.”
14. **Room Tags**: quiet, group-friendly, outlets, projector, etc.
15. **Best Room Recommendation**: “We’re 3 people, 45 minutes” → best nearby option.
16. **Grades & Weighted Progress Tracker**: add grades with % weights and see current standing.
17. **“What Do I Need to Pass?” Calculator**: calculate the required score to reach a target (e.g., 3.0).
18. **All-in-One Semester Dashboard**: schedule + grades + progress in one place for daily use.
19. **Smart Reminders (Lightweight Nudges)**: gentle prompts based on your gaps and priorities.
20. **Share Availability as a Message**: export a clean “I’m free at…” snippet for WhatsApp/DM.

Evidence of brainstorming to features for the app: [Brainstorming](https://youtu.be/XBAhuJ7s3DE)

We choose the *PAS* methodology, so the solution of the next steps could be better than the alternatives that we think.

# 2. Decision process

After an initial divergent phase, the team applied convergence strategies to select the problem and solution to be developed during the semester. During the brainstorming stage, multiple problem spaces were explored, including a peer micro-learning application, lack of real-time classroom availability information, a smart schedule and friends planner, and a parking lot management app. This divergent process was supported by brainstorming sessions, the What/Why/How method, journey maps, and group discussions.

To converge toward a single direction, the team discussed and compared the identified problems based on potential impact on students, feasibility within the course scope, and alignment with common student needs. As a result, the team decided to focus on the problem of poor schedule organization and coordination among students, which frequently leads to wasted time, inefficient planning, and difficulty finding common free time with peers.

Once the problem was selected, the team applied an ideas convergence technique based on categorization to define the main components of the solution. The proposed ideas were taken into account and refined to prioritize features that were both valuable and feasible. This process led to the selection of a mobile application that helps students organize their class schedules, track academic progress (grades and notes), and compare schedules with friends to quickly identify common free time slots. This convergence process ensured that the final solution was not chosen arbitrarily, but instead resulted from a structured evaluation of alternatives, balancing user value, technical feasibility, and relevance to the students’ context.
Also this decision process can be summarized using a PAS perspective: students face the problem of inefficient schedule organization and coordination with peers, which leads to wasted time and poor planning. Current alternatives rely on manual coordination through messaging apps or schedule screenshots, which are slow and error-prone. The proposed solution is a mobile application that centralizes schedules, tracks academic progress, and enables quick comparison with friends to identify common free time slots.
# 3. Empathy maps
### 3.1.[empathy map 1.pdf](https://github.com/user-attachments/files/25018807/empathy.map.1.pdf)
### 3.2.[empathy map 2.pdf](https://github.com/user-attachments/files/25059560/Empathy.map.Template_2026-02-04_00-49-18.pdf)
### 3.3.[Empathy Map 3.pdf](https://github.com/user-attachments/files/25062085/Empathy.map.Template_2026-02-04_04-24-13.pdf)
### 3.4.[Empathy map 4.pdf](https://github.com/user-attachments/files/25062215/Empathy.map.4.pdf)
### 3.5. [Empathy map 5.pdf](https://github.com/user-attachments/files/25109182/Empathy.map.pdf)


### 3.6 (The one that we did in class) - [Empathy map 6.pdf](https://github.com/user-attachments/files/25141488/Empathy.map.6.pdf)

# 4. Personas
### 4.1. [Persona 1.pdf](https://github.com/user-attachments/files/25112758/Persona.1.pdf)
### 4.2. [Persona 2.pdf](https://github.com/user-attachments/files/25112784/Persona.2.pdf)
### 4.3. [Persona 3.pdf](https://github.com/user-attachments/files/25115581/Persona.3.pdf)




# 5. Solution
An app to organize your class schedule, with features like tracking your progress in each subject with grades and notes. It also lets you compare your schedule with a friend’s to quickly find free time slots, so you don't waste time going back and forth. 

# Functions of the app

### 1. Login

Login will be required for user security, ensuring that their data is associated with their credentials.

### 2. Principal screen with the Schedule

The first page will display the user's schedule with:

* Left vertical axis: The hours of the day
* Top horizontal axis: The days of the week (this will depend on whether the user has a Monday-to-Friday or Monday-to-Saturday schedule. It will vary for better visibility)
* Boxes: Each box represents a user class. It will start at the time of the class and end at the height of the box when the class finishes, according to the hours on the vertical axis.
* Class name: The name of the class will be visible at a glance inside each box.
* Classroom: Inside the box, below the class name, the classroom where the class will be held will be displayed.

### 3. Screen of each class

To edit and see all the items of a class, this screen can show the name, the professor, the start and end hour, days that the class is taught, customize colors for the box of the class

### 4. Academic progression

Makes easier the user life with a control of the grades

* Automatic colaculator of final grade

### 5. Friend's schedule

To find free time with friends, the user can see the schedule of their friends.

* Same as principal screen

### 6. Match schedule's

To meet with friends:

* Relate schedules to reserve the free space in the schedules

* Create boxes in this gaps to notificate that this gap is busy

### 7. Side menu

This manu will contain all the features of the app to organize:

* Main screen with schedule
* Screen for viewing friends
* Screen for academic progress in subjects
* Edit profile
* Log out

### 8. Notifications

* Remind the classes that the user have

* Notificate when ya friend want to meet up in a free time gap