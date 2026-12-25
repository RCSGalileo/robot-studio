# Robot Studio

**Cross-platform robot simulation and workcell validation**

[中文说明](docs/README.zh-CN.md) · [Architecture](docs/architecture.md) · [Validation results](docs/validation.md) · [Development history](docs/roadmap.md)

![M0.9 · MuJoCo 4.0.1 · C++17 · Qt 6](assets/badges/stack.svg)
![Desktop targets · Linux · Windows · macOS](assets/badges/targets.svg)

Can a mobile robot pick up a sheet with both arms, turn in a narrow aisle and set it down at a second station? Robot Studio lets application engineers lay out that aisle, teach the motion and inspect the tightest clearances in an offline desktop app.

[![A mobile manipulator turns between stations A and B with a sheet held between its arms. The route and ten-step timeline are visible.](assets/screenshots/transfer.png)](assets/screenshots/transfer.png)

*Step 5 of 10 · turning at 7.50 s · 17.80 s total programmed time.* The sheet follows the taught motion. The separate [gripper experiment](#grip-dynamics) tests contact forces.

## One project across desktops

The Linux, Windows and macOS targets share a C++ workbench, a Qt interface and a local `.rproj` format. A project carries its available meshes, workcell, taught poses, base waypoints and timeline. Editing and playback run locally without a cloud service or a robot controller.

| Target | M0.9 status | Evidence |
| --- | --- | --- |
| **Linux** · x86-64 | Native build | 22/22 tests passed on Ubuntu. Qt rendering also checked at 2× scale. |
| **Windows** · 10/11 x64 | Portable build | The packaged app passed self-checks under Wine. Native hardware validation remains open. |
| **macOS** · Apple silicon | Source port and build kit | Arm64 dependencies inspected. Native build, signing and desktop checks remain open. |

This repository is a **visual project showcase**. It contains documentation and screenshots captured on Linux with the Chinese UI. Application source, robot models, project files and installers are excluded.

## From URDF to a motion program

### 1 · Build the workcell

Import a URDF, inspect the joint tree and jog individual joints. Add a rack, table and plate or bring in an STL or OBJ fixture. Move the table and its attached plate follows.

| [Robot import and joint controls](assets/screenshots/joints.png) | [Workcell layout and dimensions](assets/screenshots/layout.png) |
| --- | --- |
| ![URDF tree and joint sliders](assets/screenshots/joints.png) | ![A plate selected on a worktable beside a storage rack](assets/screenshots/layout.png) |

### 2 · Check reach before teaching the path

Drag a wrist target to solve inverse kinematics. Compare left and right reach samples with the distance to the nearest fixture. A shared grid cell tells you where to investigate a two-handed grasp. Both arms still need a feasible pose together.

| [End-effector targets](assets/screenshots/targets.png) | [Workspace and minimum clearance](assets/screenshots/workspace.png) |
| --- | --- |
| ![Two wrist handles with pose errors and joint values](assets/screenshots/targets.png) | ![Blue and violet reach samples around the robot](assets/screenshots/workspace.png) |

### 3 · Teach, time and replay

Arrange arm poses, virtual grasp and release actions, straight drives and turns on one timeline. Set a duration or let joint and base speed and acceleration limits determine it. Edit a shared pose for one step or synchronize every reference.

[![Left and right wrist paths curve across the workcell as the mobile base approaches station B](assets/screenshots/sequence.png)](assets/screenshots/sequence.png)

### 4 · Find the first obstruction

Put an obstacle in the aisle and run the same task. Playback pauses at **10.281 s**. Select the first contact pair in the [event list](assets/screenshots/events.png) to jump to its deepest overlap at **11.021 s**. Orange samples mark the estimated overlap region.

[![Red base and orange overlap samples at peak penetration during the blocked transfer](assets/screenshots/peak.png)](assets/screenshots/peak.png)

## Grip dynamics

A separate MuJoCo experiment lifts a 2.592 kg plate with four pads. Change the force per pad and watch the lift, slip and vertical support force. The panel retains its original M0.2 label inside the M0.9 suite.

[![Two grippers hold an aluminum plate at 20 N per pad while the height trace levels off](assets/screenshots/grip.png)](assets/screenshots/grip.png)

## Architecture and progress

![Shared Qt workbench with in-process kinematics and an independent MuJoCo grip worker](assets/architecture/workbench.svg)

M0.1–M0.3 established the physics experiment, desktop UI and model import. M0.4–M0.6 added layout, clearance checks and inverse kinematics. M0.7–M0.9 brought arm and base actions onto one timeline with full-sequence interference review.

The next milestone is a native Windows and Apple silicon round trip with the same project. Python SDK access, ONNX control and vision-language-action integration are [planned work](docs/roadmap.md).

**Interpretation.** The workcell uses sampled geometry and kinematic playback. Estimates can miss short contacts or overstate overlap in concave parts. Real robot commissioning requires separate validation. See [test conditions and limits](docs/validation.md).
