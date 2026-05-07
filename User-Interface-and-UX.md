# UX and UI Design

This page explains the UX and UI design process for the fitness tracking system. The interface was designed around the personas and job stories, then improved using the browser extension axe DevTools.

---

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

---

# UX Testing Tool

The system was tested using axe DevTools. This browser extension was used to scan pages for interface issues.

The main types of issues checked were:

- missing page language
- images missing alternative text
- form inputs without properly connected labels
- buttons without accessible names
- low colour contrast
- links or controls that were not descriptive enough
- status or error messages that were not clearly announced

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

Below you will find the pages that were the most critical and meant needed the most changes.

---

## Before Results Summary

| Page Tested | Issue Found | Why It Was a Problem | User Impact |
|---|---|---|---|
| Login Page | Missing page language, image missing alt text, and form labels not properly connected | The page structure was less accessible and form fields were harder for assistive technologies to identify | Users may find logging in harder, especially if relying on screen readers or keyboard navigation |
| Register Page | Form inputs needed clearer labels and page structure needed improving | Registration forms require clear labels so users understand what information is needed | Users may struggle to complete account creation correctly |
| Exercise Search Page | Search input and category select were not connected to labels using `for` and `id` | The labels were visible but not programmatically linked to the form controls | Users using assistive technology may not know what each field is for |
| Log Activity Page | Date, set amount, and notes inputs were not properly connected to labels | The form was visually understandable but less accessible technically | Users may struggle to complete the logging form confidently |
| Activities Page | Arrow links and some controls were not descriptive enough | Some controls relied on symbols or short labels | Users may not understand the purpose of controls out of context |
| General Interface | Some buttons had low contrast or unclear accessible names | Important controls were not always easy to identify | Users may hesitate, misread controls, or take longer to complete tasks |

---

# Main Issues Found

The axe DevTools scan helped identify areas where the interface could be improved.

The main issues were:

- Some buttons did not have clear accessible names.
- Some button styling had poor contrast.
- Some links, such as arrows or short actions, needed clearer descriptions.
- Some error or status messages needed clearer roles so users could notice them.

These issues were important because they could make the system harder to use, especially for users relying on assistive technology, keyboard navigation, or clear visual cues.

---

# Improvements Made After axe DevTools Testing

Based on the axe DevTools results, several UI and UX improvements were made.

| Issue Found | Improvement Made | Reason |
|---|---|---|
| Form labels not connected | Added matching `for` and `id` attributes | Makes form fields easier to understand for screen readers and keyboard users |
| Empty or unclear buttons | Added visible button text or clearer labels | Users should not have to guess what a button does |
| Low contrast button styling | Improved button colours and contrast | Important actions should be easy to read |
| Search area was not clear enough | Improved search labels and input structure | Gym beginners need to find exercises quickly |
| Error/status messages unclear | Added clearer feedback such as `role="alert"` where needed | Helps users notice important feedback |

---

# Before and After: Login Page

## Before

<img width="1897" height="680" alt="loginbefore" src="https://github.com/user-attachments/assets/d7b08f37-8c07-41f4-aebb-63bf0d402a9c" />


Before the change, the login page had accessibility issues such as missing page language and form labels that were not properly connected to the input fields. The logo image also needed meaningful alternative text.

Example before issues:

- `<html>` did not include `lang="en"`.
- Login form labels were visible but not linked to inputs using `for` and `id`.
- Error messages were shown visually but were not announced clearly.
- Some controls needed clearer accessible names.

## After

<img width="1917" height="655" alt="loginAfter" src="https://github.com/user-attachments/assets/20eafb3f-45b8-4b33-8814-0aaecf946d9b" />

After the change, the login page was improved by adding page language, proper form labels, clearer error handling, and better accessible names.

**Improvement:**  
The login form became easier to understand and more accessible because each input had a clear connected label. This helps users enter their username and password more confidently.

---

# Before and After: Register Page

## Before

<img width="1918" height="812" alt="registerbefore" src="https://github.com/user-attachments/assets/e5fd18d3-7e7a-4705-a99b-a6820c4001e3" />


Before the change, the registration page had similar form accessibility issues. Some inputs were not clearly connected to labels, which could make the form harder to understand for users using assistive technology.

## After

<img width="1893" height="742" alt="registerAfter" src="https://github.com/user-attachments/assets/9e1a25b9-5dfb-4052-997b-ca2e68efbe0f" />


After the change, the registration form was improved with clearer labels and better structure.

**Improvement:**  
The register page became easier to complete because each form field was clearer and more accessible. This reduces the chance of users entering information into the wrong field.

---

# Before and After: Exercise Search

## Before

<img width="1918" height="858" alt="activitybefore" src="https://github.com/user-attachments/assets/e24ced70-0861-450b-ac8d-7b9bd0188495" />

The axe DevTools scan showed the following problems:
- The page had 5 total issues.
- The category dropdown needed an accessible name.
- The logo image needed alternative text.
- The page needed a language attribute.
- A button needed discernible text.
- One element had poor colour contrast.

These issues were important because the exercise search page is a key part of the system. The Gym Beginner persona relies on this page to search for exercises and filter by body part. If the search form or category dropdown is not accessible, the feature becomes harder to use.


## After

<img width="1908" height="722" alt="activityAfter" src="https://github.com/user-attachments/assets/e1d374e0-b1e0-4b61-9f59-4ed188b60acd" />


| Area Tested | Before | After | Improvement |
|---|---|---|---|
| Page language | Page did not declare a language | Added `lang="en"` | Page language can now be identified correctly |
| Logo image | Image did not have suitable alternative text | Added descriptive alt text | Logo is understandable to screen reader users |
| Category dropdown | Select element had no accessible name | Added connected label and input ID | Dropdown purpose is clearer |
| Search input | Label was not fully connected | Added connected label and input ID | Search field is easier to understand |
| Button text | Button did not have discernible text | Added visible text or accessible name | Button purpose is clearer |
| Button contrast | Button text was difficult to read | Improved text/background contrast | Button is easier to read |

This improvement made the exercise search page clearer and more accessible. The category filter and search input are important because users need to find exercises quickly, especially if they do not know which exercises train a specific body part.

---

# Before and After: Dashboard

## Before

<img width="1893" height="727" alt="dashboardBefore" src="https://github.com/user-attachments/assets/4ebcdf1a-18ab-4108-8f34-2ab10ab3dad0" />

| Issue Found | What It Means | Why It Was a Problem |
|---|---|---|
| Buttons must have discernible text | A button did not have readable text or an accessible name | Users using assistive technology may not know what the button does |
| Elements must meet minimum colour contrast ratio thresholds | Some text and background colours did not contrast enough | Users may struggle to read the button or interface element clearly |
| `<html>` element must have a `lang` attribute | The page did not declare its language | Screen readers and browsers may not correctly interpret the page language |
| Images must have alternative text | The logo image did not have suitable `alt` text | Screen reader users would not know what the image represented |

The axe DevTools scan showed the following problems:

- The page had **4 total issues**.
- One button did not have discernible text.
- One element did not meet the minimum colour contrast threshold.
- The page did not include a language attribute.
- The logo image needed alternative text.

These issues were important because the dashboard is the main navigation hub of the system. Users rely on this page to access the main features, including logging activity, viewing activities, checking progress, managing goals, viewing friends, and using templates. If the dashboard has unclear buttons or accessibility issues, it affects the whole system.


## After

<img width="1897" height="753" alt="dashboardAfter" src="https://github.com/user-attachments/assets/e7ae2c63-25ea-489d-9c42-ee11d08f4350" />

After the change, each form input was given an `id`, and labels were connected using `for`. The JavaScript for adding new sets was also improved so new inputs could be labelled correctly.

**Improvement:**  
The form became easier to understand and more accessible. This supports Daniel because quick logging depends on the form being clear and easy to complete.


---

## After Results Summary

| Area Tested | Before | After | Improvement |
|---|---|---|---|
| Page language | Page did not declare a language | Added `lang="en"` | Page language can now be identified correctly |
| Logo image | Image did not have suitable alternative text | Added descriptive alt text | Logo is understandable to screen reader users |
| Button text | A button did not have discernible text | Added visible text or removed the empty button | Button purpose is clearer |
| Button contrast | Button text was difficult to read | Improved text/background contrast | Button is easier to read |
| Dashboard navigation | Action links were visually clear but could be more descriptive | Added clearer accessible labels | Main dashboard actions are easier to understand |


This improvement made the dashboard clearer and more accessible. The dashboard is one of the most important pages because it acts as the central hub for the whole webapp.

This links directly to the **University Student** persona because Daniel needs quick navigation and does not want to waste time finding features. It also supports the **Casual Fitness User** persona because Maya needs a simple and clear layout that does not feel overwhelming.

The dashboard also links to several job stories:

- **Story 7:** users want to see progress and stay motivated
- **Story 8:** users want to log workouts quickly
- **Story 9:** users want to compare current and previous performance
- **Story 10:** users want simple guidance without confusion

Overall, the axe DevTools results helped identify issues that were not obvious from only looking at the page. Fixing these issues made the dashboard easier to understand, easier to navigate, and more suitable for a wider range of users.

---

# General Fixes (before and after)

| Area Tested | Before | After | Improvement |
|---|---|---|---|
| Page language | Pages used `<html>` with no language attribute | Added `lang="en"` | Page language can be identified correctly |
| Image accessibility | Logo image did not always have useful alternative text | Added `alt="Fitness Tracker Logo"` | Image has accessible text |
| Form labels | Some labels were not connected to inputs | Added `for` and `id` attributes | Users can understand form fields more easily |
| Button readability | Some buttons were harder to read | Buttons were clearer and easier to identify | Users can recognise actions faster |
| Button names | Some buttons/controls were unclear out of context | Added clearer text or accessible labels | Button purpose is clearer |
| Search visibility | Search controls were less obvious | Search input and category filter were labelled clearly | Users can find exercises more easily |
| Page structure | Some pages were harder to scan | Layout, headings, and controls were improved | Users can move through pages more confidently |
| Accessibility issues | axe DevTools identified issues | Fixes were applied and re-tested | The interface became more accessible |

---

# Chain from Persona

The dashboard is the main hub of the webapp, so users need to understand the buttons quickly. This links to Daniel because he has limited time and needs to log workouts without wasting time. It also links to Maya because she needs a clear interface that is not overwhelming.

axe DevTools showed that the login, register and exercise search page also had issues such as missing page language, missing image alternative text, low contrast and a button without clear text. These problems could make the page harder to use for some users.

After fixing these issues, the dashboard became clearer, easier to understand, and more accessible.