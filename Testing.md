# Testing

This page explains the testing carried out for the fitness tracking system. Testing was used to check that the system works correctly, handles unexpected input safely, and reduces the chance of users seeing broken pages or errors.

The tests were added inside the source code under:

```text
app/src/test/kotlin/
```


---

**Testing Aim**

The aim of testing was to check that the main features of the webapp worked as expected.

The testing focused on:

- Page rendering
- Route behaviour
- Form structure
- Accessibility-related fixes
- Helper functions
- Empty data handling
- Invalid input handling
- Basic security concerns, such as script injection in user notes

This was important because the system is intended for users, so it should behave safely and clearly even when something unexpected happens.

---

**Test File Structure**

The automated tests were organised into separate files.

```text
app/src/test/kotlin/org/example/testing/pages/ActivityPagesTest.kt
app/src/test/kotlin/org/example/testing/pages/LoginRegisterPageTest.kt
app/src/test/kotlin/org/example/testing/pages/DashboardPageTest.kt
app/src/test/kotlin/org/example/testing/pages/IMPORTANT_TESTS.kt
app/src/test/kotlin/org/example/testing/routes/RouteTest.kt
```

| Test File | Purpose |
|---|---|
| `ActivityPagesTest.kt` | Tests activity pages, activity display, date formatting, month formatting, and search page output |
| `LoginRegisterPageTest.kt` | Tests login and registration pages, including form fields and accessibility improvements |
| `DashboardPageTest.kt` | Tests the dashboard page, main navigation cards, stats, and personal records |
| `IMPORTANT_TESTS.kt` | Tests important edge cases, validation behaviour, and security-related inputs |
| `RouteTest.kt` | Tests that important Ktor routes return the expected pages |

---

**Page Rendering Tests**

Page rendering tests check that important pages generate the correct HTML.

These tests do not require manually opening the website. Instead, they call the page-rendering functions and check whether the returned HTML contains the expected content.

| Page | What Was Tested |
|---|---|
| Login page | Username field, password field, form labels, error message |
| Register page | Name, surname, username, email, password fields, password guidance |
| Dashboard page | Main navigation cards, stats, user name, personal records |
| Activities page | Empty activity state, success messages, logged activity details |
| Exercise search page | Empty search state, category filter, search input labels |

This helped check that the main pages still displayed the content users needed.

---

**Accessibility-Related Tests**

Some tests were added to check that accessibility improvements stayed in the code.

These tests checked for:

- `<html lang="en">`
- logo alternative text
- form labels connected to inputs
- labelled search and category fields
- error messages using `role="alert"`

Example checks:

```kotlin
assertTrue(html.contains("<html lang=\"en\">"))
assertTrue(html.contains("alt=\"Fitness Tracker Logo\""))
assertTrue(html.contains("for=\"exercise-search\""))
assertTrue(html.contains("id=\"exercise-search\""))
```

These tests were useful because they helped make sure accessibility fixes were not accidentally removed later.

---

**Helper Function Tests**

Helper functions were tested because they are used to format data shown to users.

| Function | Example Input | Expected Output |
|---|---|---|
| `formatAmount` | `10.0` | `10` |
| `formatAmount` | `10.5` | `10.5` |
| `formatDate` | `2025-12-08` | `08 Dec 2025` |
| `formatMonth` | `2025-12` | `December 2025` |
| `getMonthKey` | `2025-12-08` | `2025-12` |

These tests help make sure the system displays workout history in a readable format.

---

**Route Tests**

Route tests were added to check that the main Ktor routes are connected correctly.

| Route | Expected Result |
|---|---|
| `/` | Home page returns successfully |
| `/login` | Login page returns successfully |
| `/register` | Register page returns successfully |
| `/this-page-does-not-exist` | Returns Not Found |

Route testing is useful because it checks the actual webapp routes rather than only checking the page rendering functions.

---

**Important Edge Case Tests**

The `IMPORTANT_TESTS.kt` file was added to test more important behaviour, including validation and security-related cases.

These tests checked:

- Login page has required username and password fields
- Register page has required account fields
- Password guidance is displayed
- Invalid date/month values do not crash helper functions
- Empty activity lists are handled safely
- Exercise search handles empty search input
- Exercise search handles special characters safely
- Activity notes containing script tags are escaped

This was important because users may enter unexpected input, and the system should handle this safely.

---

**Security-Related Testing**

One security-related test checked that activity notes containing script tags were escaped before being displayed.

Example risky input:

```html
<script>alert('bad')</script>
```

The test checks that this is not rendered directly as real HTML.

| Risk | Test |
|---|---|
| Script tags in notes | Checked that `<script>` was escaped |
| Special characters in search | Checked that search input was handled safely |
| Missing required form fields | Checked that important fields use `required` |
| Unclear form fields | Checked labels and input IDs |

This helps reduce the chance of unsafe user input being displayed directly on the page.

---

**Manual Testing**

Manual testing was also used alongside automated testing.

| User Journey | What Was Checked |
|---|---|
| Register account | User can create an account |
| Login | User can access the dashboard |
| Log activity | User can search for an exercise and record sets |
| View activities | User can see logged activities |
| Edit activity | User can update a logged activity |
| Delete activity | User can delete activity data |
| Use goals | User can create and view goals |
| Use templates | User can create and use workout templates |
| Use friends | User can view and manage the friends area |

Manual testing was useful because it checked the full user flow, while automated tests checked specific parts of the code.


---

**How Failed Tests Helped**

Some tests failed during development. This was useful because it showed that the tests were actually checking the code properly.

Tests failed when:

- the expected page language was missing
- route behaviour did not match the test expectation
- invalid date/month expectations did not match the helper function output
- duplicate test classes were accidentally created

<img width="951" height="545" alt="testfailed" src="https://github.com/user-attachments/assets/138024f1-4085-4bf0-8e29-c07c1a834b25" />

These failures were fixed by updating the code or correcting the tests to match the real behaviour of the system.

---

**Testing Reflection**

The testing process helped identify issues that may not have been obvious from just using the webapp manually.

The page tests helped confirm that important content was still being rendered correctly. The accessibility-related tests helped protect the fixes made after axe DevTools testing. The route tests helped check that core pages were reachable through the correct URLs. The important tests checked edge cases such as empty activity lists, invalid values, and unsafe user input.

One limitation is that not every route and database interaction was fully tested. In future development, more integration tests could be added for database actions such as creating users, saving activities, updating goals, and deleting records.

