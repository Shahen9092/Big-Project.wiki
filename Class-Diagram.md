# Class Diagram

This page explains the main structural components of the fitness tracking system.  
Instead of showing one very large diagram, the system is broken down into smaller diagrams so that each part is easier to understand.

These diagrams are simplified and focus on the most important parts of the code structure, including the application entry point, routes, pages, session handling, and the main database table classes.

---

# Overview

The system is organised into several main parts:

- `AppKt` acts as the application entry point
- `DatabaseFactory` handles database setup
- `UserSession` stores session data for logged-in users
- Route files handle requests and application logic
- Page files render the user interface
- Table classes represent the main persistent data in the database

Breaking the diagrams into smaller sections makes it easier to explain how the system works without overwhelming the reader.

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