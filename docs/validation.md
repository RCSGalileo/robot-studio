# M0.9 validation notes

[Overview](../README.md) · [中文说明](README.zh-CN.md) · [Architecture](architecture.md) · [Roadmap](roadmap.md)

These observations come from the development builds. Times below are simulation times. The example geometry and application binaries are outside this public showcase.

## Desktop coverage

| Environment | Checks completed | Remaining validation |
| --- | --- | --- |
| Ubuntu 24.04 x86-64 | 22/22 CTest cases passed in both the Linux and Qt offscreen configurations. Additional checks covered 2× scale, picking, Unicode paths and project reload. | Broader GPU and display coverage |
| Windows x64 package under Wine | Extraction and launch at 1366 × 768 with 125% scaling, full self-check, playback and interference review | Native Windows 10 and 11 checks |
| Apple silicon target | Inspected arm64 dependencies and exercised the application folder layout on Linux | Native compilation, Cocoa interaction, signing, launch and redistribution on macOS |

## A single change to the aisle

In the reference workcell a ten-step program carries a sheet between two stations. A second layout adds an obstacle to the same route. The program and timing stay fixed, which makes the effect of that change visible.

| Observation | Result |
| --- | --- |
| Reference sequence | Placement and withdrawal complete at **17.800 s** |
| Obstructed layout | First workcell contact during step 6 at **10.281 s** |
| First contact pair | Base and obstacle reach peak penetration at **11.021 s** and separate at **11.691 s** |
| At that pair's peak | Approximately **200.5 mm** penetration and **4,991 cm³** estimated overlap |
| Review list | Four workcell contact intervals, two support contacts and six potential self-contacts to review |

[![Contact log with four workcell intervals and separate tabs for support and self-contact](../assets/screenshots/events.png)](../assets/screenshots/events.png)

The first row shows the earliest pair. Another pair can penetrate more deeply later in the same step. The timeline also flags timing limits on steps 4–6 of the reference program. The 17.8 s duration describes the programmed schedule. Hardware cycle time remains unmeasured.

## Independent checks

- **Two moving slides.** Each slide passes through a plate and returns. The scan finds four distinct intervals, each with about 200 cm³ peak overlap. Excluding one plate leaves two intervals.
- **Automatic timing.** A 2 m move requested in 2 s exceeds the 0.5 m/s speed limit. With an acceleration limit of 0.8 m/s², quintic interpolation yields a 7.500 s segment.
- **Shared targets.** Editing one action by 100 mm leaves the other reference unchanged. A synchronized edit updates both. Cancelling preserves the original targets.
- **Grip rig.** At 20 N per pad, the simplified 2.592 kg plate rises about 159.46 mm and remains suspended. At 10 N per pad it slips. These values describe the dedicated experiment only.

## Reading a clearance report

Signed distances use collision primitives and convex approximations of robot meshes. Imported fixtures use oriented bounding boxes. Concave features may appear filled. The overlap estimate samples intersecting bounding regions. A discrete scan can miss very short contacts. Reach clouds also omit orientation and collision constraints. These checks guide layout review and require separate validation before physical operation.
