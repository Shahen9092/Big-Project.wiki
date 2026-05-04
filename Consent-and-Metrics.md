# Consent and Metrics

## Consent Script

“Thank you for participating in my HCI evaluation. This will take about 15 minutes. I’m testing my task management interface, not you. There are no right or wrong answers.”

**Rights:**

- “Your participation is voluntary. You can stop at any time without giving a reason.”
- “Your data will be anonymous. I’ll use a code, such as P1, instead of your name.”
- “I may take screenshots and notes. I’ll remove any identifying information.”
- “Do you consent to participate?”

---

## Participant Consent

| Participant Number | Read consent script to the participant? | Date and time that consent was given |
|---|---|---|
| P1 | X | 08/12/2025 01:24 |
| P2 | X | 08/12/2025 02:40 |
| P3 | X | 09/12/2025 10:52 |

---

## Participant 1

**Details of Participant:**  
Used keyboard-only to access the webapp.

**Notes:**

- Skip link was present, so the participant could move directly to the main content.
- Participant accidentally deleted the wrong task because the button placement was confusing.
- The participant showed visible frustration after having to rewrite the task and delete the correct one.
- Searching took extra time because the delete button functionality was not immediately obvious due to contrast issues.
- All tasks were completed, but the participant struggled to navigate efficiently because of contrast and keyboard navigation issues.

**Metrics:**

| Edit Task | Search | Undo Delete | Read |
|---|---|---|---|
| 26.1 | 14.8 | 20.3 | 21.0 |

---

## Participant 2

**Details of Participant:**  
Used a mouse and keyboard to access the webapp.

**Notes:**

- Participant was able to complete the edit task, but expected an obvious edit button rather than having to use a workaround.
- Search was completed successfully, although the participant hesitated before identifying the correct task.
- Undo delete was difficult because there was no clear undo option available.
- Participant could read most text, but some labels and buttons could have had stronger contrast.
- All tasks were completed, but some actions felt less intuitive than expected.

**Metrics:**

| Edit Task | Search | Undo Delete | Read |
|---|---|---|---|
| 21.7 | 12.8 | 15.2 | 16.4 |

---

## Participant 3

**Details of Participant:**  
Used a laptop with mouse/trackpad to access the webapp.

**Notes:**

- Participant completed the edit task but found the process longer than expected.
- Search was successful, but the participant said it would be easier if the search bar was more visually prominent.
- Undo delete caused confusion because the participant expected a clear undo message or button.
- Readability was acceptable, but the participant noted that some interface elements were not visually clear enough.
- All tasks were completed, but the participant suggested clearer button placement and better feedback after actions.

**Metrics:**

| Edit Task | Search | Undo Delete | Read |
|---|---|---|---|
| 29.4 | 16.9 | 22.7 | 22.1 |

---

# Metrics Breakdown

| Task | Target Time | Mean Time | Median Time | Range of Times | Target - Mean |
|---|---:|---:|---:|---:|---:|
| 1. Edit Task | 15-20 | 24.8 | 25.3 | 21.7-29.4 | -4.8 |
| 2. Search Task | 10-12 | 14.1 | 13.6 | 12.8-16.9 | -2.1 |
| 3. Undo Deleted Task | 6-8 | 18.5 | 17.9 | 15.2-22.7 | -10.5 |
| 4. Readability | 12-15 | 19.7 | 18.9 | 16.4-22.1 | -4.7 |

---

# Reflection / Initial Thoughts

Although all participants were able to complete the tasks, most tasks were not completed within the target time. Keyboard-only users found the system more challenging because they had to move backwards and forwards across the page, which led to higher completion times for each task.

Due to the lack of an undo feature, participants had to spend extra time manually recreating deleted tasks. This caused the highest delay in the pilot study and also led to visible frustration, especially when the wrong task was deleted by mistake.

Mouse and keyboard users were able to complete the tasks more efficiently than the keyboard-only user. However, some actions were still slower than expected because the interface was not always clear. For example, searching took extra time because the search feature and button functions were not immediately obvious.

While users were able to modify tasks, there was no clear edit button. This meant that some participants had to delete and recreate tasks instead, which made the process longer and caused inconsistent completion times across participants.

Although the system was fully usable, the data from the metrics table and the comments made by participants show that accessibility and usability gaps made the experience slower and less intuitive. The main improvements needed are adding a clear edit feature, adding an undo delete option, improving contrast and making button placement more obvious.