## System Architecture

```
User
  ↓
Browser (Client)
  ↓
Ktor Server
  ↓
Routes (API Layer)
  ↓
Database (SQLite)
```

Figure 2: High-level system architecture of the system.

The system follows a client-server architecture.

- The client (web browser) is used by users to interact with the system.
- The server is built using Ktor, which handles HTTP requests and responses.

The backend is structured into several layers:

- Routes: Handle incoming requests and define API endpoints.
- Pages: Generate user interface components.
- Models: Represent application data.
- Database layer: Manages data persistence using SQLite.

When a user performs an action (e.g. logging an activity):

1. The request is sent from the browser to the server.
2. The route processes the request.
3. The database is queried or updated.
4. The server returns a response to the client.

This architecture ensures separation of concerns, scalability, and maintainability.

This layered design improves code organisation and supports future extension.
