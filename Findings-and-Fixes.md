## Findings

| Finding | Source | Observation | WCAG | Impact (1-5) | Inclusion (1-5) | Effort (1-5) | Priority (Im + In - E) |
|---|---|---|---|---:|---:|---:|---:|
| Delete button difficult to read | Participant 1 notes | P1: “Does that say delete?” | 1.4.3 Contrast Minimum Level AA<br>1.4.4 Resize Text Level AA | 5 | 5 | 2 | 8 |
| Search task difficult to read | P2 and P4 notes | No clear search field and poor interface visibility caused trouble when locating tasks. | 4.1.3 Status Messages Level AA | 5 | 5 | 3 | 7 |
| Edit task feature missing | Metrics table, mean time 24.8 seconds | Users had to manually change or recreate a task because there was no clear edit feature. | 3.2.4 Consistent Identification Level AA | 5 | 3 | 2 | 6 |
| Undo deletion missing | Metrics table, mean time 18.5 seconds | Participant asked if they could bring back the task after deleting it by mistake. | 3.3.6 Error Prevention Level AA | 5 | 5 | 2 | 8 |

---

## Fixes To Implement

This section explains the fixes selected from the pilot study findings. The chosen fixes are based on the evidence collected from the participant notes and the metrics table.

---

## Fix 1: Add an Undo Delete Button

**Finding:**  
Undo deletion missing.

**Source:**  
Metrics table and participant notes.

**Evidence:**  
The undo deleted task had a mean completion time of 18.5 seconds, which was much higher than the target time of 6-8 seconds. Participants had to manually recreate deleted tasks because there was no undo feature. This caused delays and visible frustration during the pilot study.

**Relevant WCAG:**  
3.3.6 Error Prevention Level AA

**Impact:**  
This issue had a high impact because accidental deletion is a common user mistake. Without an undo option, users lose information and have to spend extra time recreating tasks.

**Inclusion:** 5  
**Effort:** 2  
**Priority:** 8  

When a task was deleted, the system immediately removed it with no way to recover it. This meant that if a user accidentally deleted the wrong task, they had to manually retype the task again.

This was frustrating for users and made the system slower to use. It was especially difficult for keyboard-only users because they had to navigate back through the page and recreate the deleted task manually.

Adding an undo delete button improves the system because it gives users a way to recover from mistakes. This makes the interface more forgiving, accessible, and easier to use.

The undo feature also gives users more confidence when using the system because mistakes are no longer permanent. This reduces frustration and makes the task management process feel safer.

---

## Fix 2: Add a Clear Edit Task Feature

**Finding:**  
Edit task feature missing.

**Linked Finding:**  
Edit task feature missing.

**Source:**  
Metrics table, mean time 24.8 seconds.

**Evidence:**  
The edit task had a mean completion time of 24.8 seconds, which was higher than the target time of 15-20 seconds. Users had to manually change or recreate a task because there was no clear edit feature. This made the task slower and more frustrating than it needed to be.

**Relevant WCAG:**  
3.2.4 Consistent Identification Level AA

**Impact:**  
This issue had a high impact because editing is a common action. If users make a typo or want to change task details, they should be able to update the task directly instead of deleting it and creating a new one.

**Inclusion:** 3  
**Effort:** 2  
**Priority:** 6  

During the pilot study, users struggled when they wanted to change an existing task. Instead of being able to edit the task directly, they had to delete it and recreate it. This increased the time taken to complete the task and made the system feel less efficient.

This issue affects usability because users expect an edit option to be available when managing items. Without an edit feature, small changes become more time-consuming than necessary. This can be especially frustrating if the user only needs to fix a typo or update a small detail.

Adding a clear edit task feature improves the system because users can change existing tasks without starting again. This reduces repeated work, gives users more control, and makes the interface feel more complete.

The edit feature also supports a more consistent user experience because users can manage their tasks through clear actions: create, view, edit, and delete.

---

## Why These Fixes Were Prioritised

The undo delete button was prioritised because it had the highest priority score and caused the most frustration during the pilot study. Users had no way to recover from accidental deletion, which meant they had to repeat work manually.

The edit task feature was also selected because it directly affected task management. Users should be able to correct or update a task without deleting it and starting again. Even though its priority score was slightly lower than the undo issue, it still had a clear impact on efficiency and user control.

Together, these fixes improve the system by making it easier for users to correct mistakes and manage tasks properly.

---

## Expected Improvement

After adding these fixes, users should be able to complete task management actions more efficiently.

| Fix | Expected Improvement |
|---|---|
| Undo Delete Button | Users can recover deleted tasks quickly instead of recreating them manually |
| Edit Task Feature | Users can update existing tasks without deleting and rewriting them |
| Clear task actions | Users have more control over their task list |
| Reduced repeated work | Users spend less time correcting mistakes |
| More forgiving interface | Mistakes become easier to recover from |

---

## Summary

The findings showed that users struggled most when they made mistakes or wanted to change existing tasks. The two selected fixes address this directly.

The undo delete button helps users recover from accidental deletion, while the edit task feature helps users make changes without starting again. These improvements make the system more efficient, more forgiving, and easier to use.