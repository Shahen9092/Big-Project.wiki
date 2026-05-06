# Database Design

This page explains the database design for our app. The database stores all important info: users, exercises, logged activities, activity sets, workout templates, goals and friendships. The structure was designed to keep data organised and ensure there was no redundancy
---

# Database Diagram

The diagram below shows the main tables in the database and how they are connected.

<img width="863" height="659" alt="截屏2026-05-04 00 57 53" src="https://github.com/user-attachments/assets/f8d25920-5e8b-43a0-a7b4-e85a5e7185de" />

---

# Database Overview

The system uses a relational database structure. Each main part of the fitness tracker is stored in its own table.

The main database tables are:

- `users`
- `exercises`
- `logged_activities`
- `activity_sets`
- `workout_templates`
- `workout_template_exercises`
- `goals`
- `friendships`


---

# Table Breakdown

## users

The `users` table stores account information for each user of the system.

| Field | Purpose |
|---|---|
| `id` | Unique identifier for each user |
| `name` | User's first name |
| `surname` | User's surname |
| `username` | Username used to identify the user |
| `email` | User's email address |
| `password` | Stores the user's login credential data |


**Design reason:**  
A separate users table allows each person to have their own account and their own stored fitness data. This supports personalisation and makes sure users only see their own activities and goals.

**Security consideration:**  
Passwords should be stored as hashed passwords rather than plain text but we were not able to figure that out.

---

## exercises

The `exercises` table stores the exercise library used by the system. We used an excel file to store the 60+ exercises (AI was used to generate the 60 exercises as it was tedious work)

| Field | Purpose |
|---|---|
| `id` | Unique identifier for each exercise |
| `name` | Name of the exercise |
| `category` | Body part or exercise category |
| `default_unit` | Default measurement unit (kg, minutes) |
| `notes` | Extra information about the exercise |

This table allows the system to store exercises separately from logged workouts. This means users can search and reuse exercises without creating duplicate exercise records each time.

**Design reason:**  
This supports the Gym Beginner persona because Alex does not always know which exercises train which body part. This way, the system can allow users to search and filter exercises by body part.

**Linked job stories:**

- Story 5
- Story 6
- Story 10

---

## logged_activities

The `logged_activities` table stores each workout activity for an individual user

| Field | Purpose |
|---|---|
| `id` | Unique identifier for each logged activity |
| `user_id` | Links the activity to the user who logged it |
| `exercise_id` | Links the activity to the exercise performed |
| `date` | Date the activity was completed |
| `notes` | Optional notes about the activity |

Each logged activity belongs to one user and one exercise, making it possible to build history for each user.

**Design reason:**  
This table is needed so users can track what exercises they completed and when they completed them. It supports progress tracking because users are able to look back at previous activities.

**Linked job stories:**

- Story 7
- Story 8
- Story 9

---

## activity_sets

The `activity_sets` table stores the sets linked to a logged activity.

| Field | Purpose |
|---|---|
| `id` | Unique identifier for each set |
| `activity_id` | Links the set to a logged activity |
| `set_number` | Stores the set order, such as set 1, set 2, set 3 |
| `amount` | Stores the amount completed, such as weight, reps, or time |


**Design reason:**  
Sets are stored separately because one exercise log can contain more than one set. This avoids forcing the system to store all set data in one row (less flexible)



---

## workout_templates

| Field | Purpose |
|---|---|
| `id` | Unique identifier for each workout template |
| `user_id` | Links the template to the user who created it |
| `name` | Name of the workout template |
| `description` | Description of the workout template |

Workout templates allow users to create reusable workout plans instead of choosing exercises from scratch every time.

**Design reason:**  
This supports users who want more structure in their training. It is especially useful for users like Daniel, who want to save time. Jeff may want structured plans.

**Linked job stories:**

- Story 4
- Story 8

---

## workout_template_exercises



| Field | Purpose |
|---|---|
| `id` | Unique identifier for the link |
| `template_id` | Links to a workout template |
| `exercise_id` | Links to an exercise |

This is a linking table. It is used because one workout template can contain many exercises, and one exercise can appear in many different workout templates.

**Design reason:**  
This avoids duplicating exercise data inside the workout template table.

**Relationship type:**  
Many-to-many relationship between `workout_templates` and `exercises`.

---

## goals


| Field | Purpose |
|---|---|
| `id` | Unique identifier for each goal |
| `user_id` | Links the goal to a user |
| `title` | Name or title of the goal |
| `goal_type` | Type of goal, such as strength, consistency, or endurance |
| `target_amount` | Target value the user wants to reach |
| `unit` | Unit used for the goal |
| `start_date` | Date the goal starts |
| `end_date` | Date the goal ends |
| `exercise_id` | Optional link to a specific exercise |

Goals allow users to track targets over time. A goal can be general or linked to a specific exercise.

**Design reason:**  
This supports motivation because users can set targets and track whether they are improving. It links to users like Alex and Daniel, who may lose motivation if progress is not visible.

**Linked job stories:**

- Story 7
- Story 9

---

## friendships

The `friendships` table stores social connections between users.

| Field | Purpose |
|---|---|
| `id` | Unique identifier for each friendship record |
| `requester_id` | User who sent the friend request |
| `addressee_id` | User who received the friend request |
| `status` | Status of the friendship, such as pending or accepted |

This table links users to other users. Both `requester_id` and `addressee_id` refer back to the `users` table.

**Design reason:**  
The friends feature supports motivation. It allows the system to be extended so users can connect with friends, view shared progress or encourage each other.

**Linked job stories:**

- Story 7
- Story 10

---

# Relationships Between Tables

The database uses foreign keys to connect related data.

| Relationship | Explanation |
|---|---|
| `logged_activities.user_id` → `users.id` | Each logged activity belongs to one user |
| `logged_activities.exercise_id` → `exercises.id` | Each logged activity is linked to one exercise |
| `activity_sets.activity_id` → `logged_activities.id` | Each set belongs to one logged activity |
| `workout_templates.user_id` → `users.id` | Each workout template belongs to one user |
| `workout_template_exercises.template_id` → `workout_templates.id` | Links exercises to workout templates |
| `workout_template_exercises.exercise_id` → `exercises.id` | Links workout templates to exercises |
| `goals.user_id` → `users.id` | Each goal belongs to one user |
| `goals.exercise_id` → `exercises.id` | A goal can optionally link to an exercise |
| `friendships.requester_id` → `users.id` | The user who sent the friend request |
| `friendships.addressee_id` → `users.id` | The user who received the friend request |

---

# Diagram 1: Workout Logging Relationship

This diagram shows how users log exercises and how each logged activity can contain multiple sets.

<img width="1266" height="716" alt="image1" src="https://github.com/user-attachments/assets/b8ba390c-4425-413e-84de-461708bc4497" />




---

# Diagram 2: Exercise Search and Categories

This diagram shows how exercises are stored separately from user activity.


<img width="947" height="707" alt="image2" src="https://github.com/user-attachments/assets/8141e62e-9f09-4742-9aaf-f55b84ad253c" />




---

# Diagram 3: Workout Templates Relationship

This diagram shows how users can create workout templates and connect them to exercises.

<img width="1087" height="591" alt="image3" src="https://github.com/user-attachments/assets/2989d9de-b3f4-4a92-b075-87cfc00b86a3" />



---

# Diagram 4: Goals Relationship

This diagram shows how goals are linked to users and optionally linked to exercises.

<img width="878" height="682" alt="image4" src="https://github.com/user-attachments/assets/a8b28b29-7e11-405c-a713-384768080e43" />




---

# Diagram 5: Friendships Relationship

This diagram shows how users can connect with other users.

<img width="732" height="382" alt="image5" src="https://github.com/user-attachments/assets/97d5332e-19b7-435a-9098-42b066de0b5f" />



---

# Normalisation

All databases normalised in order to remove any redundancy

For example, exercises are stored once in the `exercises` table instead of being repeated every time a user logs a workout.

We also have linking tables (3rd normal form)

This makes the database easier to manage because if an exercise name or category needs to be changed, it only needs to be updated in one place.


---

# Many-to-Many Relationships

The main many-to-many relationship in the database is between workout templates and exercises.

A workout template can contain many exercises, and the same exercise can appear in many workout templates. This is handled using the `workout_template_exercises` table.

---

# Link to User Needs

The database design supports the user needs identified in the personas and job stories.

| User Need | Database Support |
|---|---|
| Users need personal accounts | `users` table stores account data |
| Users need to search exercises | `exercises` table stores names and categories |
| Users need to log workouts | `logged_activities` stores completed activities |
| Users need to record sets | `activity_sets` stores multiple sets per activity |
| Users need to view progress | Logged activities and goals can be used to track improvement |
| Users need structured workouts | `workout_templates` and `workout_template_exercises` support reusable plans |
| Users need motivation | `goals` and `friendships` support progress and social motivation |

---

# Improvements

Possible improvements include:

- Storing dates using a proper date type rather than text.
- Storing password hashes instead of plain password values. (could not figure out)
- Adding timestamps such as `created_at` and `updated_at`.
- Adding more detailed friend features, such as friend activity feeds or shared workout progress.

These improvements would make the database more secure.

---

# Summary

The database was designed to support the main requirements of the fitness tracking system and ensuring it remains flexible.

The main design choice was to reduces duplication and makes it easier to add new features in the future.

Overall, the database supports the user needs from the personas and job stories. This includes workout logging, exercise search, progress tracking, structured workout planning and motivation.
