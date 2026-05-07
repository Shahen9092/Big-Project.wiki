# Evaluation and Reflection

---

**Overall Evaluation**

Overall, the fitness tracking system successfully meets the main aim of the project. The webapp allows users to register, log in, search for exercises, log workout activities, view previous activities, track progress, create goals, use workout templates, and manage friends.

The strongest part of the system is that the main features are connected through the dashboard. This makes the system easier to use because users can access the important pages from one central place instead of needing to remember lots of different routes.

The system also links well to the personas and job stories created earlier in the project. For example, the exercise search feature supports Alex because he does not always know which exercises train each body part. The quick logging feature supports Daniel because he has limited time. The progress and activity history pages support Jeff and Daniel because they allow users to review previous performance.

---

**Evaluation Against User Needs**

| User Need | Feature Implemented | Evaluation |
|---|---|---|
| Users need to quickly log workouts | Log Activity page | This was successful because users can search for an exercise and record sets without needing too many steps. |
| Beginners need help choosing exercises | Exercise search and category filter | This supports beginners because exercises can be searched by name or body part/category. |
| Users need to review previous workouts | My Activities page | This was successful because users can view logged activities by month and see previous sessions. |
| Users need to track progress | Progress page and dashboard stats | This helps users understand whether they are improving over time. |
| Users need motivation | Goals and friends features | These features support motivation, although they could be developed further in the future. |
| Users need a simple layout | Dashboard and clear navigation | The dashboard helps keep navigation simple and avoids hiding key features. |

---

**Evaluation Against Personas**

| Persona | Need | How the System Supports Them |
|---|---|---|
| Jeff, Personal Trainer | Needs to review progress efficiently | Dashboard stats, activity history, and progress pages help review training data. |
| Alex, Gym Beginner | Needs help knowing which exercises train each body part | Exercise search and category filtering help him find suitable exercises. |
| Daniel, University Student | Needs fast workout logging | The logging process focuses on the key details needed: exercise, date, sets, and amount. |
| Maya, Casual Fitness User | Needs simple and clear guidance | The dashboard, clear wording, and personal trainer feature help reduce confusion. |

The system does not fully meet every possible need for each persona, but it provides a strong foundation. For example, Jeff may need more advanced client management tools in the future, but the current system already includes progress and activity tracking that would support this type of user.

---

**Evaluation Against Job Stories**

| Job Story Area | System Feature | Evaluation |
|---|---|---|
| Search exercises by body part | Exercise search and category filter | Successful because users can filter exercises rather than scrolling through everything. |
| Understand what each exercise targets | Exercise category and notes | Partly successful because categories are included, but more detailed exercise descriptions could improve this further. |
| Stay motivated by seeing progress | Dashboard stats, progress page, goals | Successful because users can see activity history and targets. |
| Log workouts quickly | Log Activity page | Successful because the page focuses on the key workout information. |
| Compare current and previous performance | My Activities and Progress pages | Successful because users can view previous activities and progress data. |
| Get simple guidance | Personal Trainer feature and clear page layout | Partly successful, but the personal trainer feature could be improved further in future versions. |

---

**UX and Interface Evaluation**

The interface improved during development. The dashboard became the main hub of the system, which made the webapp easier to navigate. This was a good design choice because most users need quick access to the main features.

The main UX strengths are:

- Clear dashboard navigation
- Simple login and registration flow
- Exercise search and category filtering
- Clear workout logging form
- Activity history organised by month
- Progress and goal tracking
- Friends and templates included as extra features

The main UX weakness is that some parts of the interface could still be more polished. For example, some pages could have better spacing, clearer visual hierarchy, or more consistent button styling. However, the overall layout is understandable and usable.

---

**Accessibility Evaluation**

Accessibility was improved using axe DevTools testing. The before scans showed issues such as missing page language, missing alternative text, form labels not being connected properly, low contrast, and controls without clear accessible names.

The main improvements made were:

- Added `lang="en"` to pages
- Added logo alternative text
- Connected labels to form inputs using `for` and `id`
- Improved button readability
- Added clearer accessible names where needed
- Improved handling of error/status messages

These improvements made the interface more accessible and reduced the chance of users struggling with unclear controls.

---

**Pilot Study Evaluation**

The first pilot study helped identify usability issues. The main problems were that some buttons were difficult to read and users could not undo deletion.

The second pilot showed improvement after fixes were made.

| Task | Original Mean Time | Second Pilot Time | Improvement |
|---|---:|---:|---:|
| Undo Deleted Task | 18.5s | 7.4s | 11.1s faster |
| Readability / Button Contrast | 19.7s | 14.9s | 4.8s faster |

This shows that the changes were useful because users completed the tasks faster after improvements were made.

The undo delete feature was especially successful because it made the system more forgiving. Instead of users having to recreate deleted work manually, they could recover from mistakes more easily.

---

**Testing Evaluation**

Automated tests were added under:

```text
app/src/test/kotlin/
```

The tests covered:

- Page rendering
- Login and register forms
- Dashboard content
- Activity page output
- Helper functions
- Route behaviour
- Edge cases
- Basic security checks

The most useful tests were the important edge case tests because they checked behaviour such as empty activity lists, invalid values, and script tags in notes. This helped show that the system considered more than just normal inputs.

One limitation is that database testing was not as complete as it could have been. In the future, I would add more integration tests to check saving, editing, and deleting records directly in a test database.

---

**Technical Evaluation**

The project used a clear structure with separate areas for routes, pages, database tables, and models. This made the project easier to understand and maintain.

The main technical strengths were:

- Routes were separated by feature
- Pages were separated into rendering files
- Database tables were clearly structured
- Activities and activity sets were stored separately
- Templates used a linking table
- Goals and friendships were included for extension
- Tests were added to check important behaviour

A strong technical decision was separating logged activities from activity sets. This made the system more flexible because one activity can have multiple sets without needing extra columns such as `set1`, `set2`, or `set3`.

Another good decision was using separate tables for workout templates and template exercises. This avoided duplicating exercise data and made the system easier to extend.

---

**What Went Well**

Several parts of the project went well.

Firstly, the system developed beyond a very basic tracker. It includes workout logging, activity history, progress, goals, templates, friends, and a personal trainer feature. This makes the system feel more complete.

Secondly, the documentation became much stronger because pages such as personas, job stories, database design, class diagram, wireframe, UX testing, and testing were all linked together.

Thirdly, the second pilot showed measurable improvement. This was useful because it proved that the changes were not just cosmetic but actually improved usability.

Finally, adding automated tests improved confidence in the code because important page content and helper functions could be checked quickly.

---

**What Could Have Gone Better**

Some parts could have been improved.

One issue was that testing could have been planned earlier. Some tests were added later in the project rather than being written before or during feature development. If tests were added earlier, bugs and accessibility issues may have been found sooner.

Another issue was that some documentation was created after implementation. In future, it would be better to document design decisions as they are made so the evidence chain is easier to follow.

The UI could also be made more consistent. Although the pages are usable, some spacing, button styling, and layout details could be improved to make the system feel more professional.

---

**Limitations**

The final system has some limitations.

- The personal trainer feature could be more advanced.
- The friends feature could include more interaction, such as shared activity feeds.
- The progress page could include more graph options.
- More security testing could be added.
- More database integration tests could be written.
- The UI could be polished further.
- The system may need stronger validation for all form inputs.

These limitations do not stop the system from working, but they show areas where the project could be improved in the future.

---

**Future Improvements**

If I continued developing the system, I would improve it by adding:

- More detailed progress graphs
- Better goal completion tracking
- Stronger password hashing and account security
- More complete database tests
- Friend activity feeds
- Improved workout recommendation logic
- More consistent UI styling
- Better mobile responsiveness
- More validation for user input

The most important future improvement would be stronger security and validation, especially for account handling and user-generated content.

---

**Personal Reflection**

This project helped me understand how important it is to link design decisions to actual user needs. At the start, it is easy to focus mostly on features, but the personas and job stories made it clearer why each feature should exist.

I also learned that testing is not just about checking if the happy path works. It is also about checking what happens when data is missing, invalid, or unexpected. This was useful because it made me think more carefully about how users might actually interact with the system.

The accessibility testing was also useful because some issues were not obvious just by looking at the page. For example, a label can look correct visually but still not be properly connected to an input. This showed me that accessibility needs to be checked properly rather than assumed.

Overall, I think the project was successful because it produced a working system with clear user-centred design, testing evidence, and improvements based on feedback.

---

**Summary**

The fitness tracking system meets the main goals of the project. It allows users to log workouts, search exercises, view activity history, track progress, create goals, use templates, and manage friends.

The strongest evidence of improvement comes from the second pilot and axe DevTools testing, which showed that usability and accessibility issues were identified and fixed.

Although there are still limitations, the final system is functional, user-centred, and maintainable. The project also shows evidence of design planning, testing, evaluation, and reflection.