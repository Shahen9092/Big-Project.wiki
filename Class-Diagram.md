## Class Diagram

```mermaid
classDiagram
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

    UsersTable "1" --> "*" ActivitiesTable
    UsersTable "1" --> "*" GoalsTable
    UsersTable "1" --> "*" WorkoutTemplatesTable
    UsersTable "1" --> "*" FriendshipsTable

    ExercisesTable "1" --> "*" ActivitiesTable
    ExercisesTable "1" --> "*" GoalsTable
    ExercisesTable "1" --> "*" WorkoutTemplateExercisesTable

    ActivitiesTable "1" --> "*" ActivitySetsTable

    WorkoutTemplatesTable "1" --> "*" WorkoutTemplateExercisesTable
```

Figure 3: Class diagram showing the main table objects and relationships in the system.

The friendships table links two users through requester_id and addressee_id fields.

The class diagram reflects the main database table objects used in the Kotlin codebase. It shows how users are connected to activities, goals, friendships, and workout templates. Activities are linked to exercises and can contain multiple activity sets, which supports detailed workout tracking. Workout templates are connected to exercises through a linking table, allowing reusable training plans.

This design mirrors the structure of the database and supports modularity, reusability, and scalability.