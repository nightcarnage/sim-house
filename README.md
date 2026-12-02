# sim-house

Modular 3D WebGL house digital twin, room-level simulators, exterior/structural references, and handoff artifacts for **nightcarnage.com** and downstream engine ports (Unity Web, Unreal Engine, or C).

## Structure

* `README.md` — Repository overview, layout conventions, and workflow notes.
* `.gitignore` — Ignores temporary build outputs, local editor files, and OS artifacts.
* `webgl/` — Standalone HTML/Three.js room and space simulators (such as `dome2.html`, `stairs2.html`, and `robot_laundry_room_simulator.html`, plus separate room modules like laundry with picker robot and ground-floor electronics lab with four-point cable cam).
* `exterior/` — Garage floor plans, exterior framing references, doors, and window measurements.
* `handoff/` — Embedded room handoff specs, geometry/measurement notes, and engine-porting deliverables.

## Workflow

1. Model and refine individual rooms and spaces as self-contained modules rather than forcing monolithic whole-house merges.
2. Capture exact dimensions, constraints, and handoff specs in `handoff/` and `exterior/`.
3. Assemble verified modules and port geometry/logic into target engines (Unity, Unreal, or C) or host on `nightcarnage.com`.
