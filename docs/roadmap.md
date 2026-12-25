# Development history and roadmap

[Overview](../README.md) · [中文说明](README.zh-CN.md) · [Architecture](architecture.md) · [Validation](validation.md)

## What changed

| Milestone | Capability introduced |
| --- | --- |
| M0.1 | MuJoCo dual-gripper experiment with lift, slip and release trials |
| M0.2 | Qt desktop controls, 3D camera and live force and height readouts |
| M0.3 | URDF import, resource repair, joint controls and local project files |
| M0.4 | Worktables, racks, plates and editable workcell layout |
| M0.5 | Proximity checks, collision highlights and sampled arm workspaces |
| M0.6 | Interactive wrist targets and inverse kinematics |
| M0.7 | Taught poses, visual action sequencing and continuous playback |
| M0.8 | Mobile base waypoints, turns and dual-arm transfers between stations |
| M0.8.1 | Portable Windows trial packaging and desktop self-checks |
| **M0.9** | Full-sequence interference review, estimated overlap, fixture adjustment, shared target editing and automatic timing |

The Apple silicon port uses the M0.9 workbench. Its build kit is ready for native tests.

## Next desktop checks

1. Run the portable package on Windows 10 and 11 and build the application on an Apple silicon Mac.
2. Open one workcell on each platform. Change a waypoint, save a copy and reopen it on another operating system. Compare the embedded geometry, action order, timing and first contact.
3. Repeat with a Unicode path, external display and offline launch. Check pointer picking, wrist dragging and gripper telemetry.

## Planned extensions

| Direction | Intended workflow |
| --- | --- |
| Python SDK | Hand a project to the GUI and observe a running simulation. |
| Motion control | Evaluate ONNX joint-position policies for one stage or an entire task. |
| Vision-language-action models | Keep projects offline by default. Allow project-specific remote inference and interactive local replay. |
| Presentation | Compare cycle times across layouts and export a video of a run. |

These are development goals. M0.9 currently uses locally authored actions for the transfer demonstration.
