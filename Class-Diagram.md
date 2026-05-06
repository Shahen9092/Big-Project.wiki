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

# Diagram 1: Overall System Structure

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



**Authentication and Logging In**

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


This part of the system handles authentication and user accounts.

- `AuthRoutes` processes login and registration requests.
- `UsersTable` stores user account information.
- `UserSession` stores the logged-in user’s session data.
- `LoginPage`, `RegisterPage`, and `HomePage` are the main pages involved in account access.

This design helps ensure that users can log in and access their own workout data.




