## Evaluation

The system successfully meets its core objective of providing a flexible fitness tracking platform.

Users are able to:
- Log activities and track exercises
- Record multiple sets for each activity
- Create reusable workout templates
- Define and monitor personal goals
- Interact with other users through the friendship system

The database design ensures consistency and avoids redundancy through normalisation, while the system architecture separates concerns into clear layers. This improves maintainability and supports future extension.

---

## Strengths

One of the key strengths of the system is its modular design.

- The layered architecture (Routes, Pages, Models, Database) makes the code easier to manage and extend.
- The use of linking tables allows flexible relationships without data duplication.
- The goal system supports multiple types of tracking, making the application adaptable to different user needs.

Another strength is the clarity of the data model, which ensures that core entities (users, exercises, activities) are well structured and logically connected.

---

## Limitations

Despite its strengths, the system has some limitations.

- SQLite may not be suitable for large-scale or multi-user concurrent systems.
- The current system does not include advanced features such as real-time updates or analytics.
- Error handling and validation could be further improved in a production environment.

---

## Future Improvements

Several improvements could be made in future development:

- Migrating to a more scalable database system (e.g. PostgreSQL)
- Adding authentication and security features
- Implementing analytics (e.g. progress tracking, visualisations)
- Enhancing the user interface for better usability
- Supporting real-time features such as live updates or notifications

---

## Reflection

This project provided valuable experience in designing and implementing a full-stack system.

It helped develop skills in:
- Database design and normalisation
- Backend development using Ktor
- Structuring a system using layered architecture
- Thinking critically about scalability and maintainability

Overall, the project demonstrates a solid understanding of system design principles and provides a strong foundation for future development.