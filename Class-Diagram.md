# Class Diagram

This page explains the components of the fitness tracking system using a class diagram.  
Instead of showing one very large diagram, the system is broken down into smaller diagrams so that each part is easier to understand.
These diagrams are simplified and focus on the most important parts of the code structure, this includes: routes, pages, session handling and the main database table classes.

---

# Overview

The system is organised into several main parts:

- `AppKt` acts as the application entry point
- `DatabaseFactory` handles database setup
- `UserSession` stores session data for logged-in users
- Route files handle requests
- Page files for the UI
- Table classes represent the main persistent data in the database


---

# Overall Structure of the System

This diagram shows the main top-level structure of the application.

```mermaid
classDiagram

    class AppKt {
        +module()
    }

    class DatabaseFactory {
        +init()
    }

    class UserSession {
        +userId
        +username
    }

    class ActivityRoutes {
        +activityRoutes()
    }

    class AuthRoutes {
        +authRoutes()
    }

    class FriendRoutes {
        +friendRoutes()
    }

    class GoalRoutes {
        +goalRoutes()
    }

    class TemplateRoutes {
        +templateRoutes()
    }

    class ActivityPages
    class GoalPages
    class FriendsPage
    class TemplatePages
    class ProgressPage
    class LoginPage
    class RegisterPage
    class HomePage

    AppKt --> DatabaseFactory
    AppKt --> ActivityRoutes
    AppKt --> AuthRoutes
    AppKt --> FriendRoutes
    AppKt --> GoalRoutes
    AppKt --> TemplateRoutes

    AuthRoutes --> LoginPage
    AuthRoutes --> RegisterPage
    AuthRoutes --> HomePage
    AuthRoutes --> UserSession

    ActivityRoutes --> ActivityPages
    ActivityRoutes --> ProgressPage
    ActivityRoutes --> UserSession

    GoalRoutes --> GoalPages
    GoalRoutes --> UserSession

    FriendRoutes --> FriendsPage
    FriendRoutes --> UserSession

    TemplateRoutes --> TemplatePages
    TemplateRoutes --> UserSession
```



Due to its complexity, I broke down the class diagram into smaller parts:



# Authentication and Logging In

This section focuses on login, registration, sessions and data stored for each individual user.

```mermaid
classDiagram

    class AuthRoutes {
        +authRoutes()
    }

    class UserSession {
        +userId
        +username
    }

    class UsersTable {
        id
        name
        surname
        username
        email
        password
    }

    class LoginPage
    class RegisterPage
    class HomePage

    AuthRoutes --> UsersTable
    AuthRoutes --> UserSession
    AuthRoutes --> LoginPage
    AuthRoutes --> RegisterPage
    AuthRoutes --> HomePage
```


This part of the system handles the user accounts.

- `AuthRoutes` is for the login and registration requests.
- `UsersTable` stores user account information (username, email and password).
- `UserSession` stores the logged-in user’s session data.
- `LoginPage`, `RegisterPage`, and `HomePage` are the the pages for accessing your account.

This design helps ensure that users can register or log in and access previous workout data.


---

# Logging Workouts and Progress

This section focuses on the workout logging feature and how we decided to connect exercises with workouts and sets.

```mermaid
classDiagram

    class ActivityRoutes {
        +activityRoutes()
    }

    class ActivityPages
    class ProgressPage
    class DashboardPage
    class CalendarPage

    class ActivitiesTable {
        id
        user_id
        exercise_id
        date
        notes
    }

    class ActivitySetsTable {
        id
        activity_id
        set_number
        amount
    }

    class ExercisesTable {
        id
        name
        category
        default_unit
        notes
    }

    class UsersTable {
        id
        name
        surname
        username
        email
        password
    }

    ActivityRoutes --> ActivitiesTable
    ActivityRoutes --> ActivitySetsTable
    ActivityRoutes --> ExercisesTable
    ActivityRoutes --> ActivityPages
    ActivityRoutes --> ProgressPage
    ActivityRoutes --> DashboardPage
    ActivityRoutes --> CalendarPage

    UsersTable "1" --> "*" ActivitiesTable
    ExercisesTable "1" --> "*" ActivitiesTable
    ActivitiesTable "1" --> "*" ActivitySetsTable
```


This section is for tracking the workouts.

- `ActivitiesTable` stores each logged workout activity.
- `ActivitySetsTable` stores the sets for each activity.
- `ExercisesTable` stores exercise information.
- `UsersTable` links activities to the correct user.
- `ActivityRoutes` handles the logic for logging and viewing.
- `ActivityPages`, `ProgressPage`, `DashboardPage` and `CalendarPage` display activity-related information.

This design is behind a multidude of features such as: quick workout logging, storing multiple sets for one exercise, viewing workout history and checking progress over time

This is important for users like Daniel, who needs fast logging. Also Alex, who needs visible progress to stay motivated.


---

# Templates, Goals and Friendships

This diagram focuses on being able to structure workouts, goals and all present social features.

```mermaid
classDiagram

    class TemplateRoutes {
        +templateRoutes()
    }

    class GoalRoutes {
        +goalRoutes()
    }

    class FriendRoutes {
        +friendRoutes()
    }

    class TemplatePages
    class GoalPages
    class FriendsPage
    class FriendProfilePage
    class PersonalTrainerPage

    class WorkoutTemplatesTable {
        id
        user_id
        name
        description
    }

    class WorkoutTemplateExercisesTable {
        id
        template_id
        exercise_id
    }

    class GoalsTable {
        id
        user_id
        title
        goal_type
        target_amount
        unit
        start_date
        end_date
        exercise_id
    }

    class FriendshipsTable {
        id
        requester_id
        addressee_id
        status
    }

    class UsersTable {
        id
        name
        surname
        username
        email
        password
    }

    class ExercisesTable {
        id
        name
        category
        default_unit
        notes
    }

    TemplateRoutes --> WorkoutTemplatesTable
    TemplateRoutes --> WorkoutTemplateExercisesTable
    TemplateRoutes --> ExercisesTable
    TemplateRoutes --> TemplatePages

    GoalRoutes --> GoalsTable
    GoalRoutes --> ExercisesTable
    GoalRoutes --> GoalPages

    FriendRoutes --> FriendshipsTable
    FriendRoutes --> UsersTable
    FriendRoutes --> FriendsPage
    FriendRoutes --> FriendProfilePage
    FriendRoutes --> PersonalTrainerPage

    UsersTable "1" --> "*" WorkoutTemplatesTable
    UsersTable "1" --> "*" GoalsTable
    ExercisesTable "1" --> "*" GoalsTable
    ExercisesTable "1" --> "*" WorkoutTemplateExercisesTable
    WorkoutTemplatesTable "1" --> "*" WorkoutTemplateExercisesTable
```


These are the main components:

**Workout Templates**

- `WorkoutTemplatesTable` stores reusable workout templates created by users.
- `WorkoutTemplateExercisesTable` links templates to exercises.
- `TemplateRoutes` and `TemplatePages` handle the display.

This allows users to save structured workouts instead of selecting exercises from scratch every time. This saves time which is beneficial for all personas but especially the busy university student Daniel.

**Goals**

- `GoalsTable` stores user fitness goals.
- Goals can be linked to users and optionally to a specific exercise.
- `GoalRoutes` and `GoalPages` handle all features and display.

This supports users who want to track progress against specific targets. Once again good for Alex who struggles with motivation, having a goal fixes that.

**Friendships**

- `FriendshipsTable` stores user-to-user relationships.
- `FriendRoutes` manages friend-related logic.
- `FriendsPage`, `FriendProfilePage`, and `PersonalTrainerPage` are connected to social and profile features.

This supports social motivation.



---

# Maintainability

The class structure improves maintainability because responsibilities are separated clearly.

- Routes handle application logic.
- Pages handle rendering.
- Session handling is kept separate.
- Databases to store persistent data.

This means changes can usually be made in one part of the system without affecting everything else. One of the largest hurdles we had as a team was integrating differnt people's code together, the way we structured it meant making certain changes would not affect the rest of the code and any new additions had an intuitive placement.

For example:

- Extending workout logging mainly affects `ActivityRoutes`, `ActivitiesTable` and `ActivitySetsTable`.
- Extending templates mainly affects `TemplateRoutes`, `WorkoutTemplatesTable` and `WorkoutTemplateExercisesTable`.
- Extending social features mainly affects `FriendRoutes` and `FriendshipsTable`.

This makes the system easier to debug, test and scale if necessary. Overall, the design supports the main features of the system while keeping the project organised.