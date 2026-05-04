<img width="863" height="659" alt="截屏2026-05-04 00 57 53" src="https://github.com/user-attachments/assets/f8d25920-5e8b-43a0-a7b4-e85a5e7185de" />

Figure 1: Database schema showing relationships between core entities.

## Database Design

The database is designed to support a flexible and scalable fitness tracking system.

The core entity is the **user**, which is linked to most other components of the system.

- Each user can log multiple activities (one-to-many relationship).
- Each activity is associated with a specific exercise and can contain multiple sets, allowing detailed tracking of workout performance.
- Exercises are stored separately to ensure consistency and reuse across activities and goals.

The system also supports goal setting:
- A user can define multiple goals, optionally linked to a specific exercise.

Social functionality is implemented through a friendships table:
- It models relationships between users using requester and addressee fields.

Workout templates are introduced:
- Users can create reusable workout plans.
- Each template can include multiple exercises via a linking table.

This design ensures:
- Data normalisation
- Flexibility
- Scalability
