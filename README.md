# STREET IRON LEGENDS — HYPER EDITION

> *A next-generation, browser-based 2D fighting game powered by computer vision and motion capture. Step into the arcade, become the controller, and throw real punches to execute devastating pixel-art combos.*

Step into the ultimate arcade experience without ever touching a controller. **STREET IRON LEGENDS — HYPER EDITION** fuses classic 90s pixel-art fighting game aesthetics with cutting-edge, real-time body tracking. Become the controller as you punch, kick, block, and dodge your way to victory against AI opponents.

## 🕹️ Tracking Setup: MediaPipe Integration

The motion capture system leverages Google's **MediaPipe Pose** library directly in the browser to achieve real-time, low-latency tracking without needing external plugins or powerful hardware.

- **Pose Detection Model:** Uses MediaPipe Pose with `modelComplexity: 0` for ultra-fast, real-time inference suitable for gaming, prioritizing frame rate and responsiveness over extreme precision.
- **Camera Input:** Driven by the `@mediapipe/camera_utils` library, the game streams webcam data at a lightweight 160x120 resolution to ensure the AI model runs flawlessly at 60 FPS.
- **Landmark Extraction:** The system tracks 33 2D body landmarks in real-time. For the combat logic, the engine primarily focuses on the upper body: Nose (0), Left/Right Shoulders (11, 12), and Left/Right Wrists (15, 16).
- **HUD Integration:** The camera feed is mirrored horizontally and drawn onto a mini-canvas on the retro game cabinet, providing players with an in-game "body-cam" overlay featuring a cyberpunk skeleton overlay.

## 🥋 Motion Capture to Combat Translation

The game continuously analyzes the coordinate deltas of your body's landmarks to trigger character actions. Here's how your physical movements seamlessly map to in-game actions:

- **Movement (Lean Left / Right):**
  - Evaluates the normalized X-coordinate of the Nose (`lm[0]`).
  - If `n.x < 0.36`, the character moves right.
  - If `n.x > 0.64`, the character moves left.
  - Staying centered (`0.36 <= n.x <= 0.64`) returns the character to a neutral idle state.

- **Punch (Fast Wrist Thrust / Arm Extension):**
  - **Velocity Trigger:** Activates if the Right Wrist (`lm[16]`) experiences rapid horizontal movement across consecutive frames (`dRX > 0.1`).
  - **Distance Trigger:** Alternatively, it activates if the distance between the Right Wrist and Right Shoulder extends beyond 1.45x the player's shoulder width (`Math.abs(rw.x - rs.x) > shW * 1.45`), simulating a full, extended cross punch.

- **Kick (Upward Wrist Flick):**
  - A stylized gesture due to lower-body tracking constraints: Triggers if the Right Wrist moves upward rapidly (`dRY > 0.11`) AND crosses above the Y-coordinate of the Right Shoulder (`rw.y < rs.y`).

- **Block (Hands to Face):**
  - Calculates the Euclidean distance (`Math.hypot`) between either wrist and the nose.
  - If the Right Wrist OR Left Wrist is brought within a tight threshold (`< 0.14`) of the face, the character enters a defensive guard state, drastically reducing incoming damage.

## 💥 Game Physics & Combat Engine

The internal game physics are built from scratch using HTML5 Canvas, explicitly designed to emulate the tight, responsive kinematics of classic 90s fighting games.

- **State Machine Engine:** Characters operate on a strict frame-based state machine (`0=IDLE, 1=WALK, 2=PUNCH, 3=KICK, 4=BLOCK, 5=HURT, 6=DOWN, 7=SUPER, 8=UPPER`). Actions lock states for specific frame durations to dictate startup, active, and recovery frames.
- **Hit Detection (AABB):** Implements precise Axis-Aligned Bounding Box (AABB) collision detection between active attack hitboxes (tied to exact animation frames) and opponent hurtboxes.
- **Kinematics & Friction:** Horizontal velocity (`vx`) is integrated into position `x` per frame, paired with an aggressive friction multiplier (`vx *= 0.75`) to ensure snappy stops and weighty, deliberate movement.
- **Collision & Pushback:** Simple geometric separation pushes overlapping characters apart to prevent clipping. On successful hits or blocks, massive knockback velocity is injected into the defender's `vx`.
- **Impact VFX (Hit Stop & Screen Shake):** Heavy hits artificially freeze the game loop for a calculated number of frames (`hitStop`) and offset the entire rendering context with decaying random variables (`shakeI`, `shakeT`) to maximize visual impact.
- **Dynamic AI:** The CPU opponent employs a phase-based AI that constantly evaluates distance (`absDist`) and player state. It autonomously switches between spacing, pressure, baiting, and executing frame-perfect punishes when the player whiffs an attack.
