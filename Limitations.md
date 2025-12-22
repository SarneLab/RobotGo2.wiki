## 5. Limitations

While the system demonstrates robust behavior under nominal conditions, several limitations are acknowledged:

- Vision-based target detection relies on sufficient lighting and unobstructed views.
- The vision pipeline is designed to track a single active target at a time, using a target-locking mechanism for temporal stability, and does not     currently support simultaneous multi-target reasoning or prioritization.
- Distance estimation in APPROACH is inferred indirectly from bounding box size rather than true depth.
- Behavior logic is rule-based and does not adapt dynamically to changing environments.

These limitations were accepted as design trade-offs in favor of system clarity, stability, and real-time performance.
