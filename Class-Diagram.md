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

**Logging Workouts and Progress**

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


This section supports the core fitness tracking functionality.

- `ActivitiesTable` stores each logged workout activity.
- `ActivitySetsTable` stores the individual sets linked to each activity.
- `ExercisesTable` stores exercise information.
- `UsersTable` links activities to the correct user.
- `ActivityRoutes` handles the logic for logging, viewing, and managing activity data.
- `ActivityPages`, `ProgressPage`, `DashboardPage`, and `CalendarPage` display activity-related information.

This design iw behind a multidude of features such as: quick workout logging, storing multiple sets for one exercise, viewing workout history and checking progress over time

This is important for users like Daniel, who needs fast logging. Also Alex, who needs visible progress to stay motivated.


