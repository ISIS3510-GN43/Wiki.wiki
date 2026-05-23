# 1. Value proposition

Our value proposition is to centralize and simplify the academic life of university students on a single mobile platform, reducing wasted time and the mental load associated with scattered semester organization. With a built-in schedule builder that stores classrooms, days, and times in one place, a friend network that allows for instant comparison of free time, and a grade tracker with weighted averages and a "What Do I Need to Pass?" calculator that eliminates the errors of manual calculation, the app addresses the three main points of friction in student life. By integrating schedule management, social coordination, and academic progress tracking into an intuitive experience with offline support for limited connectivity, Worqee empowers students to make faster, more informed decisions and focus on what truly matters: their academic performance.

The revenue model will be hybrid and scalable to maximize student adoption and capture institutional value: a freemium plan (basic schedule creator and schedule sharing with a limited number of friends) that encourages word-of-mouth marketing, and a premium subscription for students with advanced features (tracking academic progress, smart alerts, attendance history, unlimited schedule sharing with friends, and personal performance analytics). We are not starting with partnerships with universities, study halls, or businesses: in the initial phase, monetization will be direct to the user through affordable monthly/annual subscriptions and in-app purchases for specific features. We will complement this with optional microtransactions—for example, reservations managed from the app when the user requests them—and student promotions to accelerate conversion. The strategy prioritizes organic growth, optimizing the freemium-to-premium conversion, and maximizing retention through continuous value and pricing tailored to students; institutional integrations or pilot programs would only be considered after validating traction and privacy.

# 2. Micro-optimization strategies

## 2.1 kotlin
We defined three scenarios (one for each participant in the subgroup) to implement the different improvements.

### Scenario 1: Loading the friends list
The user opens the friends section for the first time. The app makes an API call, parses the user list, and renders it on the screen. The time from when the user taps the button until the list appears visible is measured.

#### Micro-optimization strategie

#### CPU Performance before optimization

<img width="1656" height="87" alt="image" src="https://github.com/user-attachments/assets/92c636b8-8bfa-43fc-9280-27cf925315a2" />

<img width="1663" height="705" alt="image" src="https://github.com/user-attachments/assets/04eae095-bc0e-4180-b5fe-3dbfa489cbf6" />


As we can see in the CPU graph above, a fairly sharp peak is reached around the 5-second mark and remains elevated for approximately another 5 seconds. This is due to the moment the user enters the friends section, as the application calls the API, blocking the thread while waiting for the server's response. Furthermore, when the response arrives, the app immediately parses the entire list, converting each element into a User object. This involves reading and casting each field for each user one by one. Even before this parsing is complete, the cache is updated with resource-intensive operations. Finally, when all of this finishes, as we can see in the graph, CPU usage stabilizes.

Now, regarding the cores, cores CP0 and CPU1 show dense, continuous blocks of orange activity during these loading seconds. CPU4 also shows a dense block with the main thread occupied during this process. The other cores continue to show scattered and low activity.

#### CPU Performance after optimization

<img width="1218" height="60" alt="image" src="https://github.com/user-attachments/assets/3e9aca20-678b-43ab-a932-b3aec8bbbb64" />

<img width="1218" height="518" alt="image" src="https://github.com/user-attachments/assets/f126a5f2-02b0-4103-901d-62b6c7af8ca3" />

After optimization, we can see that the peak in the graph above was reduced in both size and duration. This peak begins to rise around the 6-second mark and stabilizes at the 8-second mark. This reflects that the app no ​​longer waits for a server response to display content, but loads directly from the database. The peak corresponds solely to the API synchronization that occurs when the UI is already visible to the user.

Now, regarding the cores, we can see that CPU 0 shows isolated and very thin peaks, exactly like the peak in the graph above, indicating that there were no blocking events on the main thread. CPU 1 still shows a small block corresponding to synchronization, and CPU 4 no longer shows a large block but rather very small blocks, indicating that the main thread was not occupied for an extended period.


#### RAM Performance before optimization

<img width="1606" height="304" alt="image" src="https://github.com/user-attachments/assets/bfaabd6b-1893-49f8-90e7-cf4d3339669c" />


In the image above, the Process Memory RSS graph shows a clearly distinguishable three-phase behavior that directly corresponds to the operations performed by FriendsRepository.getFriends().

Initially, the Total and Allocated lines remain stable at their base values ​​of 128 MB and 32 MB, respectively, during the initial interval. This represents the app's normal state before the user taps the friends button. File Mappings, Shared, and Swapped-Out remain completely flat throughout the trace, confirming that the memory impact is exclusive to the friends loading operation.

Then, Total rises significantly above 128 MB, and Allocated exceeds 32 MB, forming that characteristic steep peak. This is the most critical moment of the scenario and occurs because the code simultaneously has three representations of the same data in memory: the raw JSON response, the User objects being built one by one with all their fields, and the previous list that still exists in the cache.

Once deleteAll() and insertAll() finish executing in the cache, all temporary objects from the parsing process are left without active references. The garbage collector detects and cleans them up at once, generating the sharp and characteristic drop seen in Total and Allocated as they return to their base values.

#### RAM Performance after optimization

<img width="1600" height="302" alt="image" src="https://github.com/user-attachments/assets/4295cf6e-89f0-478d-9654-2b8bf576fc58" />

In the following image, we can see that Total remains virtually flat at around 128 MB with smooth ripples and no sharp spikes. This reflects that the app no ​​longer has three copies of the data in memory simultaneously because Room returns objects from the cache directly without going through Retrofit's raw JSON parsing. Allocated shows two small, smooth bumps separated by a lull, both below the peak level of the previous image. The first bump represents the cache read with friendDao.getAll() and the immediate rendering of the list. The second, smaller bump represents the synchronization moment when Retrofit fetches the fresh data and insertAll() updates the cache. Between these two bumps, the line drops smoothly, indicating that the garbage collector had minimal and manageable workload, completely different from the sharp drop seen previously. File Mappings, Shared, and Swapped-Out remain completely flat, just as before, confirming that the optimization did not affect any other memory areas.


### Scenario 2: Registering a grade and viewing the updated average
The user enters a subject, adds a grade with its value and percentage, and waits to see the recalculated weighted average on the screen. The time between confirming the grade and when the new average appears is measured.

#### Micro-optimization strategie

#### CPU Performance before optimization

<img width="1218" height="682" alt="image" src="https://github.com/user-attachments/assets/22f052b8-d493-4f9b-b098-f6ed656f1851" />

As we can see in the graph above, this value is moderately high throughout the trace, reflecting normal app activity with Firebase and Retrofit running in the background. There is a clearly visible peak around the 7-second mark, which is the key moment in the scenario when the user confirms the grade and the app triggers all the chained operations at once. After the peak, the line drops but doesn't return completely to zero, indicating that Firebase Analytics and Firestore continue processing the `grade_added` event in the background after the UI has already displayed the result.
Regarding the CPU cores, all show activity around the 7-second mark, since in this scenario the Firestore, cache, and connectivity threads are all triggered simultaneously.

#### CPU Performance after optimization

<img width="1219" height="680" alt="image" src="https://github.com/user-attachments/assets/937e0c76-4dcc-4f63-bd0a-43ed963a00c7" />

As we can see in the graph above, it maintains the same baseline, and the peak around the 7-second mark is still there, but visually it appears slightly narrower and less sustained than before, reflecting that incremental computation finishes faster than iterating through the entire list.

Now, regarding the CPU cores, CPU 3 shows the most noticeable difference, as its activity after the 5-second mark is less dense because the garbage collector has fewer temporary objects to clean up since it doesn't recalculate the entire list. The other cores maintain very similar behavior since many threads are still being accessed simultaneously. The optimization doesn't eliminate the peak or radically transform the graph because the heaviest operations are the communication with the Firestore, which remains the same. However, the critical moment is reduced, and the workload on the garbage collector is eased.

#### RAM Performance before optimization

<img width="1595" height="299" alt="image" src="https://github.com/user-attachments/assets/02d8d10f-c792-41e7-a4d3-d76b8fd29e42" />

In the following image, we can see that Total shows a sharp, narrow spike that rises above 128 MB at the exact moment the user confirms the note, and then drops rapidly. This spike is narrower and less sustained than the one in scenario 1, which makes sense because scenario 2 is a more immediate and faster operation than loading an entire list of users. Allocated rises above 32 MB, forming a peak similar to that of scenario 1 but narrower, and then drops sharply. This drop represents the garbage collector simultaneously cleaning up the temporary objects it created. File Mappings, Shared, and Swapped-Out remain completely flat, confirming that the memory impact is exclusive to the moment of note confirmation.

#### RAM Performance after optimization

<img width="1604" height="302" alt="image" src="https://github.com/user-attachments/assets/4bd3482c-080f-439c-887c-c0666032ba41" />

In the following image, we can see that Total remains completely flat at 128 MB with no visible spikes throughout the entire trace. This reflects that the app no ​​longer accumulates massive temporary objects when confirming a note because the incremental calculation operates only on the new note without creating intermediate variables for the entire list. Allocated shows only a very slight, almost imperceptible ripple, barely exceeding 32 MB, and immediately returning to the baseline without any abrupt drop in the garbage collector. This small ripple corresponds only to the objects that are inevitably created from the new grade object. File Mappings, Shared, and Swapped-Out remain completely flat, just as in all the previous scenarios.

### Scenario 3: Opening the weekly schedule
The user opens the main schedule view upon launching the app. The time from when the app opens until the class blocks for the week are fully rendered is measured.

#### Micro-optimization strategie

#### CPU Performance before optimization

<img width="1215" height="682" alt="image" src="https://github.com/user-attachments/assets/03007ab5-438b-4042-91bc-49b2dc5cf3d6" />

We can see that the top graph shows the largest and most sustained peak of all the scenarios. This peak begins to rise around the 3-second mark and remains high and wide until around the 7-second mark. This perfectly reflects that the app is waiting for a response from the server, parsing the entire Schedule with its Subjects, each Subject with its Grades and Days, and rendering all the class blocks simultaneously before displaying anything to the user.

Regarding the cores, we can see that CPU 0, CPU 1, and CPU 2 show dense, continuous blocks of color within the same time window, indicating that these cores were working at maximum capacity throughout that interval. This is the most intense pattern seen in the three scenarios.

CPU 4 also shows a dense, colorful block in the same interval, reflecting the main process occupied during the full load.

Finally, the remaining cores maintain scattered activity, representing normal background noise.

#### CPU Performance after optimization

<img width="957" height="564" alt="image" src="https://github.com/user-attachments/assets/c8d9e220-3dd6-464d-a13c-8ce70bb0f817" />

We can see that in the graph above, instead of the wide, sustained 4-second peak from before, there is now a first narrow, sharp peak around the 3-second mark, corresponding to the instant loading from the local cache, and a second, smaller bump around the 6-second mark, corresponding to the background synchronization with the server. Between these two peaks, the line almost returns to the dark base, confirming that the UI was already visible to the user long before the synchronization occurred.

Regarding the cores, we can observe that CPU 0 shows a small block at the 3-second mark and then scattered activity, which means that the main thread quickly finished its work by reading the cache. CPUs 1 and 2 show small, thin blocks, which confirms that parsing is no longer done all at once, but rather the app first displays the cache and then updates. CPUs 3 and 4 show little activity, which means that the threads and the garbage collector are working normally. Finally, the other cores show the second moment around the 6-second mark, which corresponds to synchronization with the server; however, they show less intense activity than before the optimization.

#### RAM Performance before optimization

<img width="1594" height="321" alt="image" src="https://github.com/user-attachments/assets/4346dbec-8962-45e8-8630-2855b3a89a5b" />

In the following image, we can see that Total exhibits the most characteristic behavior of this scenario: a sustained rise that remains above 128 MB for an extended period before dropping, forming a wide plateau instead of the narrow peak of scenario 2. This sustained plateau reflects the app keeping the entire nested object structure in memory for several seconds while it finishes parsing and rendering, unable to release anything until the entire process is complete.
Allocated shows the highest and most sustained peak of the three scenarios, clearly exceeding 32 MB and remaining elevated throughout the loading interval. This is because all objects in the entire structure of the semester are being simultaneously built on the heap before any content is displayed to the user. The subsequent drop is sharp and represents the garbage collector cleaning up all the temporary objects from the cascading parsing process once rendering is finished.

File Mappings shows a slight increase during the loading interval, which makes sense because when the app is first opened, it accesses more system files to initialize Firebase, Room, and Retrofit simultaneously.
Shared and Swapped-Out remain stable with no changes, confirming that the impact is solely due to the scheduled loading operation.

#### RAM Performance after optimization

<img width="1610" height="330" alt="image" src="https://github.com/user-attachments/assets/3f72ea6c-fa0f-4dbf-bf78-5a4c457f5fb7" />

In the following image, we can see that Total shows an initial bump around the first third of the trace, corresponding to loading from the local cache, and a second, smaller bump separated by a lull, corresponding to background synchronization with the server. Both bumps are noticeably lower than the sustained plateau in the previous image, and between them, the line returns almost to its baseline value, confirming that the UI was already visible to the user during that lull. Allocated replicates the same pattern of two smooth ripples, both below 32 MB and without any abrupt drops in the garbage collector. The first bump is higher than the second because the cache read from Room constructs the Schedule, Subject, Grade, and Day objects once, while the second bump, from synchronization, only updates the objects that changed. The absence of abrupt drops confirms that the garbage collector never had to perform an aggressive pass because the pressure on the heap was never high enough. File Mappings remains stable and flat throughout the trace, unlike the previous image where it showed a slight rise. This confirms that when loading from cache, the app doesn't need to access as many system files simultaneously. Shared and Swapped-Out remain completely flat, just as in all scenarios.

## 2.2 Flutter

# 3. Implemented views during this Sprint

# 4. Functionalities

## 4.1 kotlin
## 4.2 Flutter
# 5. Business questions
## 5.1 kotlin
1. How frecuently is being used the functionality of "what do I need to pass?"? (type 3) (Samuel Escobar)
## 5.2 Flutter
# 6. Ethics Video

[Ethics Video](https://youtu.be/HOLf2bJ8faY)