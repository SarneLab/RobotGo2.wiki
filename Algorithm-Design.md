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


## 3.2 FOLLOW Logic (UWB-Based Control)

The FOLLOW state represents the default and most stable operating mode of the system.  
In this state, the robot continuously tracks a remote UWB tag and maintains a relative position using distance- and orientation-based control.

### Control Inputs

The FOLLOW logic consumes the following inputs from the UWB state:
- Estimated distance to the tag
- Estimated orientation (yaw) relative to the tag
- Operator button states (used for safety and shutdown)

These inputs are updated asynchronously by the UWB state manager and are always available to the motion controller.

### Control Strategy

Motion in the FOLLOW state is governed exclusively by the UWB-based controller.  
Visual information is processed in parallel but does not influence motion commands while the system remains in FOLLOW.

The control strategy can be summarized as follows:
- Forward velocity is proportional to the distance error relative to a predefined dead band.
- Angular velocity is proportional to the orientation error, with additional slowdown applied for large angles.
- Dead bands are used to prevent oscillations and unnecessary micro-adjustments.
- Velocity commands are smoothed to ensure stable and continuous motion.

### Behavioral Guarantees

The FOLLOW state provides several important guarantees:
- The robot maintains responsive tracking even if vision processing is delayed or temporarily unavailable.
- Motion commands are predictable and bounded by configured limits.
- The system remains in a safe and recoverable state when no valid visual target exists.

The system remains in FOLLOW until a valid visual target is detected and the transition conditions to APPROACH are satisfied.


## 3.3 APPROACH Logic (Vision-Based Control)

The APPROACH state is entered once a valid visual target has been detected and successfully locked.  
In this state, motion control is transferred from the UWB-based controller to a vision-based control strategy that aligns and moves the robot toward the target.

### Control Inputs

The APPROACH logic consumes the following vision-derived inputs:
- A stabilized bounding box provided by the TargetLock mechanism
- Horizontal center error (`ex`) between the target box and the ROI center
- Vertical size-based error (`ey`) derived from the target box height relative to the ROI

These values are recomputed continuously while the target lock remains active.

### Control Strategy

Motion commands in the APPROACH state are computed directly from visual errors:
- Angular velocity (`wz`) is proportional to the horizontal error `ex`, steering the robot toward the center of the target.
- Forward/backward velocity (`vx`) is proportional to the vertical error `ey`, serving as a proxy for distance to the target.
- Separate gain and saturation limits are applied to translational and rotational motion to ensure stable behavior.

Dead zones are applied around both errors to avoid oscillations when the target is nearly centered or at the desired distance.

### Target Stabilization

To prevent rapid switching between detections, the APPROACH logic relies on the TargetLock component to enforce temporal consistency:
- The lock associates detections across frames using spatial overlap.
- Short detection dropouts are tolerated without immediately abandoning the target.
- If the lock is lost beyond a predefined threshold, the system exits APPROACH and safely returns to FOLLOW.

### Termination Condition

The APPROACH state terminates when the target is considered reached.  
This condition is defined by the vertical error magnitude falling below a predefined tolerance:

- `|ey| < SIZE_TOL`

Once this condition is satisfied, the system stops motion and transitions to the HOLD state.

### Design Rationale

Vision-based control is intentionally isolated to the APPROACH state:
- It enables precise alignment and positioning relative to the target.
- It avoids interference with the more stable UWB-based tracking logic.
- It ensures that failures in visual perception do not compromise the default FOLLOW behavior.


## 3.4 Target Locking & Temporal Stability

Reliable vision-based control requires temporal consistency.  
Raw object detections produced by a single-frame detector may fluctuate across frames due to noise, partial occlusions, or brief detection failures. To address this, the system employs a target locking mechanism that stabilizes visual targets over time.

### Role in the Vision Pipeline

Initial object detections are produced by a YOLO-based detector and filtered according to confidence, size, and region-of-interest constraints.  
The TargetLock component operates on top of these detections and selects a single target to track consistently across frames.

The output of the TargetLock is a stabilized bounding box that can be safely consumed by the decision layer and vision-based controller.

### Lock Acquisition and Maintenance

- A target lock is acquired when a valid candidate is detected and selected.
- Subsequent detections are associated with the locked target using spatial overlap across frames.
- Short detection dropouts are tolerated without immediately abandoning the target.
- A configurable miss budget defines how many consecutive frames may be missed before the lock is released.

### Failure Handling

If the lock cannot be maintained beyond the allowed miss threshold, the system considers the visual target unreliable.  
In this case, the lock is reset and the decision logic transitions back to the FOLLOW state, ensuring safe and predictable recovery.

### Design Rationale

The target locking mechanism provides:
- Temporal stability for vision-based control
- Robustness against noisy or intermittent detections
- A clean separation between perception stabilization and motion control

By isolating temporal consistency within the vision pipeline, the rest of the system can operate on reliable, decision-ready visual inputs.


## 3.5 HOLD Logic & Feedback

The HOLD state represents the terminal phase of a successful approach sequence.  
Once the target is considered reached, the system transitions into HOLD to provide a clear and bounded completion behavior before returning to normal operation.

### Behavior During HOLD

While in the HOLD state:
- All motion commands are set to zero, ensuring the robot remains stationary.
- Visual and UWB inputs are ignored for control purposes.
- Feedback actions such as audio cues and predefined gestures are triggered to signal task completion.

The HOLD state is time-bound and does not depend on sensor input once entered.

### Timing and Cooldown

Upon entering HOLD, a fixed timer (`HOLD_SECONDS`) is started.  
The system remains in HOLD until the timer expires, at which point:

- The target lock is reset.
- A cooldown timer (`COOLDOWN_SECONDS`) is activated.
- The system transitions back to the FOLLOW state.

The cooldown mechanism prevents immediate re-entry into APPROACH, ensuring that the system does not repeatedly trigger the same interaction in rapid succession.

### Design Rationale

The HOLD state provides:
- A clear and observable completion signal for the user
- Temporal separation between consecutive interaction cycles
- A deterministic exit path back to the default FOLLOW behavior

By explicitly separating task completion from continuous control, the system maintains predictable behavior and avoids unintended oscillations or retriggering.



