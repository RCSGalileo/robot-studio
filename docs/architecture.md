# How the desktop app works

[Overview](../README.md) · [中文说明](README.zh-CN.md) · [Validation](validation.md) · [Roadmap](roadmap.md)

![Shared desktop application with distinct workcell and grip simulation paths](../assets/architecture/workbench.svg)

## What travels with the project

The editor resolves a URDF and its mesh references locally. If a mesh is missing, the user can inspect substitute geometry and repair the reference. The project records the missing resources so the next person can see where the preview is incomplete.

A saved `.rproj` bundles the robot description, resolved mesh data, fixtures, object transforms, taught poses, base waypoints, actions and view settings. This lets the recipient inspect an assembly without recreating the author's directory tree. The reader checks resource integrity during loading. The cross-platform handoff is designed around that file, with native round-trip testing still in progress.

## Shared C++17 and Qt 6 workbench

The main application keeps the workcell and timeline in one desktop process. Import and save operations run in background tasks. MuJoCo 4.0.1 supplies the kinematics, Jacobians and geometric distance queries.

1. **Teach.** Drag one or both wrist targets. A damped least-squares solver respects joint limits and reports residual error. Orientation constraints are optional.
2. **Schedule.** Combine arm poses with straight drives and turns. Each moving segment follows a quintic curve. Automatic timing uses the slowest constrained axis so the axes finish together.
3. **Review.** Sample each segment independently of display frame rate. Group consecutive contacts by object pair and retain the start, peak and end times. Seeking reconstructs the pose at the requested time.
4. **Revise.** Adjust a fixture at the problem frame and scan again. A local edit to a shared point creates a separate target unless the user chooses to update all references.

The workcell uses a virtual attachment for the sheet during transfer. The operator can see changes in relative hand position, but the model does not enforce a rigid two-hand grasp or predict slip.

## Dedicated grip experiment

The gripper window starts a local worker process for a fixed physics model. The worker advances contact dynamics at a 0.5 ms timestep and sends state back to the GUI. A display copy drives the view. Slowing playback helps inspect a slip without changing the physics timestep.

## Platform-specific work

| Platform | Rendering and delivery |
| --- | --- |
| Linux | OpenGL with an EGL offscreen path. A separate Qt rendering configuration exercises shared desktop behavior. |
| Windows | Qt offscreen rendering with desktop OpenGL. The portable folder carries the application, runtime libraries and Qt platform plugin. |
| macOS | The Apple silicon port uses Qt Cocoa, an offscreen OpenGL context and display-scale-aware picking. The build kit stages app bundles with relative library paths and checks the extracted ZIP. Native execution remains to be verified. |

The application runs offline. Python SDK integration and remote inference are future work.
