## Findings

| Finding | Source | Observation | WCAG | Impact (1-5) | Inclusion (1-5) | Effort (1-5) | Priority (Im + In - E) |
|---|---|---|---|---:|---:|---:|---:|
| Delete button difficult to read | Participant 1 notes | P1: “Does that say delete?” | 1.4.3 Contrast Minimum Level AA<br>1.4.4 Resize Text Level AA | 5 | 5 | 2 | 8 |
| Search task difficult to read | P2 and P4 notes | No clear search field and poor interface visibility caused trouble when locating tasks. | 4.1.3 Status Messages Level AA | 5 | 5 | 3 | 7 |
| Edit task feature missing | Metrics table, mean time 24.8 seconds | Users had to manually change or recreate a task because there was no clear edit feature. | 3.2.4 Consistent Identification Level AA | 5 | 3 | 2 | 6 |
| Undo deletion missing | Metrics table, mean time 18.5 seconds | Participant asked if they could bring back the task after deleting it by mistake. | 3.3.6 Error Prevention Level AA | 5 | 5 | 2 | 8 |

---

## Fixes To Implement

This section explains the fix selected from the pilot study findings. The chosen fix is based on the evidence collected from the participant notes and the metrics table.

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

---

## Explanation

When a task was deleted, the system immediately removed it with no way to recover it. This meant that if a user accidentally deleted the wrong task, they had to manually retype the task again.

This was frustrating for users and made the system slower to use. It was especially difficult for keyboard-only users because they had to navigate back through the page and recreate the deleted task manually.

Adding an undo delete button improves the system because it gives users a way to recover from mistakes. This makes the interface more forgiving, accessible, and easier to use.

---

## Original Issue

Before the fix, deleting a task removed it straight away.

```text
User clicks delete
Task is removed
No undo option is shown
User has to recreate the task manually