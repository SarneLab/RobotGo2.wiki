## 3.1 Behavior State Machine (FOLLOW / APPROACH / HOLD)

The high-level decision logic is implemented as a three-state finite state machine (FSM).  
The FSM consumes two primary inputs:
1) the latest UWB remote state (distance / orientation / buttons), and  
2) a stabilized visual target estimate produced by the vision pipeline (YOLO detections + TargetLock).

The FSM updates a shared behavior state that is later consumed by the motion controller.

### State Diagram

```mermaid
stateDiagram-v2
  direction TB

  [*] --> FOLLOW

  FOLLOW --> APPROACH: Valid visual target detected
  APPROACH --> FOLLOW: Target lost
  APPROACH --> HOLD: Target reached
  HOLD --> FOLLOW: Hold completed

  note right of FOLLOW
    FOLLOW
    ------
    Default behavior.
    Robot tracks the UWB tag.
    Vision runs in parallel
    without affecting motion.
  end note

  note right of APPROACH
    APPROACH
    --------
    Robot aligns and moves
    toward the visual target
    using vision-based feedback.
  end note

  note right of HOLD
    HOLD
    ----
    Robot stops at the target,
    provides feedback, and waits
    for a fixed duration.
  end note
```

### Transition Table (Formal Conditions and Actions)

The following table formalizes the high-level transitions shown in the state diagram.  
While the diagram presents an intuitive, human-readable view of the behavior flow, this table specifies the exact conditions and actions used in the implementation.

| Current State | Transition Label (Diagram) | Formal Condition | Actions Performed | Next State |
|---|---|---|---|---|
| FOLLOW | Valid visual target detected | Chair candidates exist AND `TargetLock` is inactive AND `now >= cooldown_until` AND `lock.acquire(candidates, roi_rect)` succeeds | Initialize `target_box`; reset motion commands (`vx = 0`, `wz = 0`) | APPROACH |
| FOLLOW | — | Acquisition fails or system still in cooldown | Continue UWB-based following | FOLLOW |
| APPROACH | Target lost | `TargetLock` inactive OR `lock.box == None` | Clear `target_box`; reset vision-based control | FOLLOW |
| APPROACH | Target reached | `abs(ey) < SIZE_TOL` | Stop motion; set `hold_until = now + HOLD_SECONDS` | HOLD |
| HOLD | — | `now < hold_until` | Maintain stop (`vx = 0`, `wz = 0`); provide feedback (audio + gesture) | HOLD |
| HOLD | Hold completed | `now >= hold_until` | Start cooldown: `cooldown_until = now + COOLDOWN_SECONDS`; reset `TargetLock`; clear `target_box` | FOLLOW |

**Notes**
- The conditions above correspond directly to the transitions illustrated in the state diagram.  
- Vision-based variables (`ex`, `ey`) are computed only in the APPROACH state and are ignored in FOLLOW and HOLD.  
- The cooldown mechanism prevents immediate re-triggering of the APPROACH state after completing a HOLD cycle.


