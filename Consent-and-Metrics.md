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

The pilot study showed that all participants were able to complete the tasks, but most tasks took longer than the target time. This suggests that the system was usable, but not yet efficient or intuitive enough.

Keyboard-only use was especially challenging. The keyboard-only participant had to move backwards and forwards through the page more often, which increased completion times and made the experience feel slower. Although the skip link helped the participant move directly to the main content, other parts of the interface still needed clearer focus order, better button placement, and stronger visual contrast.

The largest issue was the lack of an undo feature. When participants made a mistake while deleting a task, they had to manually recreate the deleted task. This caused the highest delay in the study and led to visible frustration. This shows that an undo feature would be very useful because accidental deletion is a realistic user error.

The edit task also took longer than expected. While users were able to modify tasks, the lack of a clear edit button meant some participants had to delete and recreate tasks instead. This made the process slower and more inconsistent across participants.

The search task was completed more quickly than the other tasks, but users still took slightly longer than the target time. This suggests that the search feature was useful, but it could be made more visible and easier to identify.

Readability was also a concern. Participants could complete the task, but contrast issues and unclear button visibility made the interface slower to use. This shows that accessibility improvements are needed, especially for users who rely on keyboard navigation or need clearer visual cues.

Overall, the system was functional, but the pilot study highlighted several usability and accessibility issues. The main improvements needed are a clear edit button, an undo delete feature, better contrast, clearer button placement, and improved keyboard navigation.