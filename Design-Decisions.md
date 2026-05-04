## Design Decisions

Several key design decisions were made to ensure the system is scalable, maintainable, and easy to extend.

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