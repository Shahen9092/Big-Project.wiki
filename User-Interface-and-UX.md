# UX and UI Design

This page explains the UX and UI design process for the fitness tracking system. The interface was designed around the personas and job stories, then improved using evidence from axe DevTools accessibility testing.


# Link to Personas

The personas influenced the main design choices.

| Persona | UX Need | Design Response |
|---|---|---|
| Personal Trainer | Needs to review progress efficiently | Progress and activity history were included |
| Gym Beginner | Does not know which exercises train each body part | Exercise search and body-part filtering were included |
| University Student | Has limited time and needs quick logging | The workout logging process was kept simple |
| Casual Fitness User | Can feel overwhelmed by too much information | The interface uses simple wording and clearer layouts |

---

# Link to Job Stories

The job stories helped identify what users needed to achieve in the system.

| Job Story | User Need | Design Choice |
|---|---|---|
| Story 5 | User wants to search exercises by body part | Exercise search/filtering |
| Story 6 | User wants to understand what each exercise targets | Exercise categories and notes |
| Story 7 | User wants motivation from seeing progress | Progress/activity history |
| Story 8 | User wants to log workouts quickly | Simple logging form |
| Story 9 | User wants to compare current and previous performance | Activity history/progress page |
| Story 10 | User wants simple guidance | Clear wording and simple layout |

This shows that the interface was designed from user needs rather than only technical features.

---

# Accessibility and UX Testing Tool

The system was tested using **axe DevTools**. This browser extension was used to scan pages for accessibility and interface issues such as:

- missing form labels
- low contrast
- unclear button names
- missing accessible names
- page structure issues
- heading or landmark issues
- controls that may be difficult for assistive technologies to understand

axe DevTools was useful because it provided evidence of problems in the interface before improvements were made. The tool was then used again after changes to check whether the issues had improved.

---

# Pages Tested with axe DevTools

The following pages were checked:

- Home page
- Login page
- Register page
- Exercise search page
- Log activity page
- Activity history page
- Progress page
- Goals page
- Friends page
- Workout templates page

---

# Before axe DevTools Improvements

Insert screenshot of axe DevTools results before improvements here:

![axe DevTools Before Results](INSERT-BEFORE-AXE-SCREENSHOT-HERE)

## Before Results Summary

| Page Tested | Issue Found | Why It Was a Problem | User Impact |
|---|---|---|---|
| Log Activity Page | INSERT ISSUE FOUND HERE | INSERT WHY IT MATTERED HERE | Users may struggle to understand or complete the form |
| Exercise Search Page | INSERT ISSUE FOUND HERE | INSERT WHY IT MATTERED HERE | Users may take longer to find exercises |
| Activities Page | INSERT ISSUE FOUND HERE | INSERT WHY IT MATTERED HERE | Users may struggle to identify buttons or actions |
| Login/Register Page | INSERT ISSUE FOUND HERE | INSERT WHY IT MATTERED HERE | Users may find forms harder to use |

---

# Main Issues Found

The axe DevTools scan helped identify areas where the interface could be improved.

The main issues were:

- Some buttons or controls were not visually clear enough.
- Some form inputs needed clearer labels.
- Some areas of the page needed better structure.
- Some important controls needed clearer accessible names.
- Some text and button styling needed stronger readability.

These issues were important because they could make the system harder to use, especially for users who rely on clear labels, readable buttons, and predictable page structure.

---

# Improvements Made After axe DevTools Testing

Based on the axe DevTools results, several UI and UX improvements were made.

| Issue Found | Improvement Made | Reason |
|---|---|---|
| Buttons were difficult to identify clearly | Button styling and contrast were improved | Users need to quickly understand available actions |
| Some form fields needed clearer labels | Labels were added or improved | Users need to understand what each input is asking for |
| Search area was not clear enough | Search input and button were made more visible | Gym beginners need to find exercises quickly |
| Page structure could be clearer | Headings and layout were improved | Users should be able to scan the page easily |
| Some controls were not descriptive enough | Button wording was made clearer | Users should not have to guess what an action does |

---

# Before and After: Button Contrast

## Before

Insert screenshot of button before contrast improvement here:

![Button Contrast Before](INSERT-BUTTON-BEFORE-IMAGE-HERE)

Before the change, some buttons were harder to read or did not stand out enough from the rest of the page. This could cause hesitation because users had to spend longer identifying the correct action.

## After

Insert screenshot of button after contrast improvement here:

![Button Contrast After](INSERT-BUTTON-AFTER-IMAGE-HERE)

After the change, button text and button background were made clearer. This made key actions easier to identify and reduced the chance of users pressing the wrong control.

**Improvement:**  
The interface became easier to scan, and important buttons became more obvious.

---

# Before and After: Form Labels

## Before

Insert screenshot of form before label improvement here:

![Form Labels Before](INSERT-FORM-BEFORE-IMAGE-HERE)

Before the change, some form inputs were not labelled clearly enough. This could make the form harder to understand, especially for users relying on keyboard navigation or assistive technologies.

## After

Insert screenshot of form after label improvement here:

![Form Labels After](INSERT-FORM-AFTER-IMAGE-HERE)

After the change, form fields were given clearer labels so users could understand what information needed to be entered.

**Improvement:**  
The form became easier to understand and less likely to cause confusion.

---

# Before and After: Exercise Search

## Before

Insert screenshot of exercise search before improvement here:

![Exercise Search Before](INSERT-SEARCH-BEFORE-IMAGE-HERE)

Before the change, the search area was not as visually clear as it could have been. This could make it harder for users to quickly find exercises.

## After

Insert screenshot of exercise search after improvement here:

![Exercise Search After](INSERT-SEARCH-AFTER-IMAGE-HERE)

After the change, the search input and search controls were made clearer and easier to locate.

**Improvement:**  
This supports the Gym Beginner persona because users can find exercises by name or body part more easily.

---

# After axe DevTools Improvements

Insert screenshot of axe DevTools results after improvements here:

![axe DevTools After Results](INSERT-AFTER-AXE-SCREENSHOT-HERE)

## After Results Summary

| Page Tested | Issue Before | Change Made | Result After |
|---|---|---|---|
| Log Activity Page | INSERT BEFORE ISSUE | INSERT CHANGE MADE | INSERT AFTER RESULT |
| Exercise Search Page | INSERT BEFORE ISSUE | INSERT CHANGE MADE | INSERT AFTER RESULT |
| Activities Page | INSERT BEFORE ISSUE | INSERT CHANGE MADE | INSERT AFTER RESULT |
| Login/Register Page | INSERT BEFORE ISSUE | INSERT CHANGE MADE | INSERT AFTER RESULT |

---

# Before and After Comparison

| Area Tested | Before | After | Improvement |
|---|---|---|---|
| Button readability | Some buttons were harder to read | Buttons were clearer and easier to identify | Users can recognise actions faster |
| Form labels | Some inputs were not clear enough | Labels were improved | Users better understand forms |
| Search visibility | Search controls were less obvious | Search input was made clearer | Users can find exercises more easily |
| Page structure | Some pages were harder to scan | Layout and headings were improved | Users can move through pages more confidently |
| Accessibility issues | axe DevTools identified issues | Fixes were applied and re-tested | The interface became more accessible |

---

# Evidence Chain

The design process followed this evidence chain:

```text
Persona need → Job story → Interface design → axe DevTools test → Issue found → Fix made → axe DevTools retest