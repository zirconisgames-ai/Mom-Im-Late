# Status and Evidence Rules

- **PROPOSED:** suggested, not accepted.
- **APPROVED:** explicitly accepted by the owner.
- **PLANNED:** specified for future work.
- **IN_PROGRESS:** implementation underway.
- **IMPLEMENTED:** exists in the project.
- **TESTED:** a named test passed.
- **BLOCKED:** dependency/decision prevents progress.
- **DEFERRED:** intentionally postponed.
- **REJECTED:** explicitly declined.

Evidence rules:
- Design documentation supports APPROVED/PLANNED, not IMPLEMENTED.
- A prefab file proves existence, not correct rendering or gameplay.
- A successful compile proves compilation, not runtime correctness.
- A reproducible play test proves only the behaviors observed.
- An Android build proves build success, not performance on every device.

Always state what was inspected, what was tested and what remains unverified.
