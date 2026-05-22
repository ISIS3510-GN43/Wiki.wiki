# 1. Value proposition

Our value proposition is to centralize and simplify the academic life of university students on a single mobile platform, reducing wasted time and the mental load associated with scattered semester organization. With a built-in schedule builder that stores classrooms, days, and times in one place, a friend network that allows for instant comparison of free time, and a grade tracker with weighted averages and a "What Do I Need to Pass?" calculator that eliminates the errors of manual calculation, the app addresses the three main points of friction in student life. By integrating schedule management, social coordination, and academic progress tracking into an intuitive experience with offline support for limited connectivity, Worqee empowers students to make faster, more informed decisions and focus on what truly matters: their academic performance.

The revenue model will be hybrid and scalable to maximize student adoption and capture institutional value: a freemium plan (basic schedule creator and schedule sharing with a limited number of friends) that encourages word-of-mouth marketing, and a premium subscription for students with advanced features (tracking academic progress, smart alerts, attendance history, unlimited schedule sharing with friends, and personal performance analytics). We are not starting with partnerships with universities, study halls, or businesses: in the initial phase, monetization will be direct to the user through affordable monthly/annual subscriptions and in-app purchases for specific features. We will complement this with optional microtransactions—for example, reservations managed from the app when the user requests them—and student promotions to accelerate conversion. The strategy prioritizes organic growth, optimizing the freemium-to-premium conversion, and maximizing retention through continuous value and pricing tailored to students; institutional integrations or pilot programs would only be considered after validating traction and privacy.

# 2. Micro-optimization strategies

## 2.1 kotlin
We defined three scenarios (one for each participant in the subgroup) to implement the different improvements.

### Scenario 1: Loading the friends list
The user opens the friends section for the first time. The app makes an API call, parses the user list, and renders it on the screen. The time from when the user taps the button until the list appears visible is measured.

#### CPU Performance before optimization

<img width="1661" height="87" alt="image" src="https://github.com/user-attachments/assets/42f1d286-8ec0-4ed6-bce4-234908c6de23" />

<img width="1663" height="705" alt="image" src="https://github.com/user-attachments/assets/04eae095-bc0e-4180-b5fe-3dbfa489cbf6" />


As we can see in the CPU graph above, a fairly sharp peak is reached around the 5-second mark and remains elevated for approximately another 5 seconds. This is due to the moment the user enters the friends section, as the application calls the API, blocking the thread while waiting for the server's response. Furthermore, when the response arrives, the app immediately parses the entire list, converting each element into a User object. This involves reading and casting each field for each user one by one. Even before this parsing is complete, the cache is updated with resource-intensive operations. Finally, when all of this finishes, as we can see in the graph, CPU usage stabilizes.

Now, regarding the cores, cores CP0 and CPU1 show dense, continuous blocks of orange activity during these loading seconds. CPU4 also shows a dense block with the main thread occupied during this process. The other cores continue to show scattered and low activity.

### Scenario 2: Registering a grade and viewing the updated average
The user enters a subject, adds a grade with its value and percentage, and waits to see the recalculated weighted average on the screen. The time between confirming the grade and when the new average appears is measured.

### Scenario 3: Opening the weekly schedule
The user opens the main schedule view upon launching the app. The time from when the app opens until the class blocks for the week are fully rendered is measured.
## 2.2 Flutter

# 3. Implemented views during this Sprint

# 4. Functionalities

## 4.1 kotlin
## 4.2 Flutter
