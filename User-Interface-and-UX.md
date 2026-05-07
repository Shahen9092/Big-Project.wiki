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

This shows that the interface was designed from user needs rather than only technical features.

---

# Accessibility and UX Testing Tool

The system was tested using **axe DevTools**. This browser extension was used to scan pages for accessibility and interface issues.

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

---

# Before axe DevTools Improvements

Insert screenshot of axe DevTools results before improvements here:

![axe DevTools Before Results](INSERT-BEFORE-AXE-SCREENSHOT-HERE)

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

- The `<html>` element did not include `lang="en"`.
- Some images did not have alternative text.
- Some form labels were visible but not properly connected to inputs using `for` and `id`.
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
| Missing page language | Added `lang="en"` to HTML pages | Helps browsers and assistive technologies identify the page language |
| Images missing alternative text | Added descriptive `alt` text to logo images | Ensures images have meaningful accessible text |
| Form labels not connected | Added matching `for` and `id` attributes | Makes form fields easier to understand for screen readers and keyboard users |
| Empty or unclear buttons | Added visible button text or clearer labels | Users should not have to guess what a button does |
| Low contrast button styling | Improved button colours and contrast | Important actions should be easy to read |
| Search area was not clear enough | Improved search labels and input structure | Gym beginners need to find exercises quickly |
| Error/status messages unclear | Added clearer feedback such as `role="alert"` where needed | Helps users notice important feedback |

---

# Before and After: Login Page

## Before

Insert screenshot of login page before axe improvements here:

![Login Page Before](INSERT-LOGIN-BEFORE-IMAGE-HERE)

Before the change, the login page had accessibility issues such as missing page language and form labels that were not properly connected to the input fields. The logo image also needed meaningful alternative text.

Example before issues:

- `<html>` did not include `lang="en"`.
- Login form labels were visible but not linked to inputs using `for` and `id`.
- Error messages were shown visually but were not announced clearly.
- Some controls needed clearer accessible names.

## After

Insert screenshot of login page after axe improvements here:

![Login Page After](INSERT-LOGIN-AFTER-IMAGE-HERE)

After the change, the login page was improved by adding page language, proper form labels, clearer error handling, and better accessible names.

**Improvement:**  
The login form became easier to understand and more accessible because each input had a clear connected label. This helps users enter their username and password more confidently.

---

# Before and After: Register Page

## Before

Insert screenshot of register page before axe improvements here:

![Register Page Before](INSERT-REGISTER-BEFORE-IMAGE-HERE)

Before the change, the registration page had similar form accessibility issues. Some inputs were not clearly connected to labels, which could make the form harder to understand for users using assistive technology.

## After

Insert screenshot of register page after axe improvements here:

![Register Page After](INSERT-REGISTER-AFTER-IMAGE-HERE)

After the change, the registration form was improved with clearer labels and better structure.

**Improvement:**  
The register page became easier to complete because each form field was clearer and more accessible. This reduces the chance of users entering information into the wrong field.

---

# Before and After: Exercise Search

## Before

Insert screenshot of exercise search before improvement here:

![Exercise Search Before](INSERT-SEARCH-BEFORE-IMAGE-HERE)

Before the change, the search field and category dropdown were visible but not properly connected to their labels. This meant the page was understandable visually, but not as strong from an accessibility perspective.

Example before issues:

- Search input did not have a connected label.
- Category dropdown did not have a connected label.
- Search icon was not marked as decorative.
- Some action links needed clearer descriptions.

## After

Insert screenshot of exercise search after improvement here:

![Exercise Search After](INSERT-SEARCH-AFTER-IMAGE-HERE)

After the change, the search field and category dropdown were given proper labels using matching `for` and `id` values. Decorative icons were also hidden from assistive technologies.

**Improvement:**  
This supports the Gym Beginner persona because users can find exercises by name or body part more easily. It also makes the form more accessible because the purpose of each input is clearer.

---

# Before and After: Log Activity Form

## Before

Insert screenshot of log activity form before improvement here:

![Log Activity Before](INSERT-LOG-ACTIVITY-BEFORE-IMAGE-HERE)

Before the change, form labels such as Date, Set 1, and Notes were visible but not properly connected to the input fields. This made the form weaker for accessibility, even though it was visually readable.

Example before issues:

- Date input had no connected label.
- Set amount input had no connected label.
- Notes input had no connected label.
- Dynamically added set inputs did not create proper linked labels.

## After

Insert screenshot of log activity form after improvement here:

![Log Activity After](INSERT-LOG-ACTIVITY-AFTER-IMAGE-HERE)

After the change, each form input was given an `id`, and labels were connected using `for`. The JavaScript for adding new sets was also improved so new inputs could be labelled correctly.

**Improvement:**  
The form became easier to understand and more accessible. This supports Daniel because quick logging depends on the form being clear and easy to complete.

---

# Before and After: Button Contrast

## Before

Insert screenshot of button before contrast improvement here:

![Button Contrast Before](INSERT-BUTTON-BEFORE-IMAGE-HERE)

Before the change, some buttons were harder to read because the text and background colours did not stand out enough. This could cause hesitation because users had to spend longer identifying the correct action.

## After

Insert screenshot of button after contrast improvement here:

![Button Contrast After](INSERT-BUTTON-AFTER-IMAGE-HERE)

After the change, button text and button background were made clearer. This made key actions easier to identify and reduced the chance of users pressing the wrong control.

**Improvement:**  
The interface became easier to scan, and important buttons became more obvious.

---

# Before and After: Activity Controls

## Before

Insert screenshot of activities page before improvement here:

![Activity Controls Before](INSERT-ACTIVITY-CONTROLS-BEFORE-IMAGE-HERE)

Before the change, some controls used short labels or symbols, such as month arrows. These were visually understandable but less descriptive for users who need clearer accessible names.

## After

Insert screenshot of activities page after improvement here:

![Activity Controls After](INSERT-ACTIVITY-CONTROLS-AFTER-IMAGE-HERE)

After the change, controls were made clearer using more descriptive labels or accessible names.

**Improvement:**  
Users can better understand the purpose of controls without needing to guess from visual context alone.

---

# After axe DevTools Improvements

Insert screenshot of axe DevTools results after improvements here:

![axe DevTools After Results](INSERT-AFTER-AXE-SCREENSHOT-HERE)

## After Results Summary

| Page Tested | Issue Before | Change Made | Result After |
|---|---|---|---|
| Login Page | Missing language and unconnected form labels | Added `lang="en"` and connected labels to inputs | Login form became clearer and more accessible |
| Register Page | Registration inputs needed clearer labels | Added/improved labels and input IDs | Register form became easier to complete |
| Exercise Search Page | Search and category fields were not properly labelled | Added `for` and `id` links for form controls | Search form became more accessible |
| Log Activity Page | Date, set, and notes inputs needed connected labels | Added connected labels and improved dynamic set labelling | Logging form became clearer |
| Activities Page | Some controls were short or unclear | Added clearer button/link descriptions | Controls became easier to understand |
| General Interface | Low contrast or unclear button controls | Improved button styling and accessible names | Interface became easier to read and navigate |

---

# Before and After Comparison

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

# Evidence Chain

The design process followed this evidence chain:

```text
Persona need → Job story → Interface design → axe DevTools test → Issue found → Fix made → axe DevTools retest