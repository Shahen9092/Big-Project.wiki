[text](url)## Design Decisions

Several key design decisions were made to ensure the system is scalable and maintable, I also ensured that any design decision would be linked to a user story

# Decision 1: Web Navigation<br>
The system uses links to be able to move between pages in the web app (logging, progress report, view activies)

**Linked Personas**

- University Student
- Casual Fitness User
- Gym Beginner

**Linked Job Stories**

- Story 7
- Story 8
- Story 9
- Story 10

**Reason**<br>
This helps users quickly find the main features of the system. It reduces confusion and supports faster workout logging and general use.

---

# Decision 2: Exercise Search

**Design Decision**<br>
The exercise section includes a way for users to find exercises more easily and also ebing able to filter by body part.

**Linked Personas**

- Gym Beginner
- Casual Fitness User

**Linked Job Stories**

- Story 5
- Story 6
- Story 10

**Reason**<br>
Alex is a gym beginner and does not always know which exercises train which body part. Without search or filtering, he would need to scroll through a long list of exercises and would not know which ones would be suitable. This would make the system harder to use, especially for a beginner.

**Impact on the User**<br>
This allows users to find relevant exercises more quickly. It also helps beginners learn which exercises match their goals, this transforms the app from a simple logger which a notepad could emulate, to useful gym tool used to find relevant exercises.


---

# Decision 3: Quick Logging

**Design Decision**<br>
The workout logging feature allows users to record key workout information such as the exercise, sets, repetitions, and weight.

**Linked Personas**

- University Student
- Gym Beginner

**Linked Job Stories**

- Story 7
- Story 8
- Story 9

**Reason**<br>
Daniel needs to log workouts quickly because he is balancing fitness with university work and social stuff. The system therefore needs to make logging simple and not require unnecessary extra steps.

**Impact on the User**<br>
This helps users record their workouts efficiently. It also means users can return later and compare their previous performance so they han progressively overload.


---

# Decision 4: Progress and Activity History

**Design Decision**<br>
The system includes activity history so users can review previous workouts and see how they are improving over time.

**Linked Personas**

- Personal Trainer
- Gym Beginner
- University Student

**Linked Job Stories**

- Story 3
- Story 7
- Story 9

**Reason**<br>
Jeff needs progress information to evaluate training. Alex and Daniel also need visible progress to stay motivated and improvess where necessary. Without progress information, the system would only store workouts but would not help users reflect on their training and make improvements where necessary.

**Impact on the User**<br>
Users can look back at previous activity instead of relying on memory. This supports motivation and better decision-making when planning for workouts.


---
# Decision 5: Friends List and Social Motivation

**Design Decision**<br>
A friends list feature was considered so users could view shared progress with friends and feel more motivated to stay consistent with training.

**Linked Personas**

- Gym Beginner
- University Student
- Casual Fitness User

**Linked Job Stories**

- Story 7
- Story 8
- Story 9
- Story 10

**Reason**<br>
Alex can struggle with motivation, Daniel wants to stay consistent despite a busy university schedule and Maya may need encouragement to keep using the system. A friends list supports these users by making fitness feel less isolated and giving users a reason to return to the webapp.

**Impact on the User**<br>
This feature could help users stay motivated by allowing them to connect with friends and encourage each other by viewing eachother's progress. It also supports consistency because users may be more likely to keep logging workouts.

A competitive leaderboard was also considered but this could make the system feel intimidating for beginners and casual users. A friends list focuses more on encouragement rather than competition.


---

# Decision 6: Clear Wording and Simple Layout

**Design Decision**<br>
The interface uses simple wording and a layout that is easy on the eyes.

**Linked Personas**

- Casual Fitness User
- Gym Beginner
- University Student

**Linked Job Stories**

- Story 5
- Story 6
- Story 8
- Story 10

**Reason**<br>
Maya can feel overwhelmed by complicated fitness advice and Alex is still learning about exercises. The system therefore needs to avoid confusing language and make actions clear, less tech-confident people can use the wep app easily.

**Impact on the User**<br>
Reduces hesitation and makes the system more accessible to users with different levels of fitness knowledge as actions are clear.


---

# Decision 7: Accessibility and Readability Improvements

**Design Decision**<br>
The interface was designed with accessibility in mind, including readable text and improved contrast.

**Linked Personas**

- Casual Fitness User
- University Student
- Gym Beginner

**Linked Job Stories**

- Story 8
- Story 10

**WCAG**<br>
This decision supports accessibility considerations such as readable text and contrast. It also supports a more inclusive interface for users who may struggle with low contrast or unclear button placement.


---

### 1. Separation of Concerns

The system is structured into layers (Routes, Pages, Models, Database) to separate responsibilities.

- Routes handle API logic
- Pages manage user interface rendering
- Models represent data structures
- The database layer handles persistence

This separation improves code organisation, makes debugging easier, and allows independent modification of components.

---

### 2. Normalised Database Design

The database is designed using normalisation principles to reduce redundancy.

- Exercises are stored separately and referenced by activities and goals
- Activity sets are stored in a separate table to support multiple sets per activity

This ensures data consistency and improves flexibility when extending the system.

---

### 3. Use of Linking Tables

Linking tables are used to model many-to-many relationships.

- `workout_template_exercises` links templates and exercises
- `friendships` models relationships between users

This approach allows flexible relationships without duplicating data.

---

### 4. Flexible Goal System

The goals table allows users to define different types of goals.

- Goals can optionally be linked to exercises
- Users can track different metrics using the `unit` field

This design supports future extension (e.g. time-based goals, weight-based goals).

---

### 5. Choice of SQLite

SQLite is used as the database system due to its simplicity and lightweight nature.

- No server setup required
- Easy integration with Ktor
- Suitable for small to medium-scale applications

This makes development faster and reduces system complexity.

---

### 6. Scalability Considerations

Although the system is simple, the design supports future scaling:

- Clear layering allows migration to larger frameworks
- Database structure supports additional features (e.g. social features, analytics)

This ensures the system can grow without major redesign.