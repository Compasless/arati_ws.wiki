# The packages

Eight ROS 2 packages under [`src/`](https://github.com/Compasless/arati_ws/blob/main/src). One page each, written so someone who has
never seen this codebase can find where a thing lives and how to run it.

![Package map](https://github.com/Compasless/arati_ws/blob/main/docs/assets/diagrams/package-map.svg?raw=true)

| Package | Lines | Tests | What it is |
|---|---|---|---|
| [`arati_control`](arati_control) | 9.9k | 888 | Every verb's implementation, and the boundary between us and the board. A library — it owns no ROS nodes. |
| [`arati_manager`](arati_manager) | 7.5k | 438 | The one node that talks to the board: the link, the action server, the state topic, the operator tools. |
| [`arati_vision`](arati_vision) | 27k | 1219 | Cameras, the Hailo detector, tracking and the visual lock, optical flow, optics and calibration, the mission console. |
| [`arati_localization`](arati_localization) | 4.5k | 348 | Where the vehicle is: the invariant filter, replay of late measurements, course priors, the heading anchor and prop fixes. |
| [`arati_planner`](arati_planner) | 7.3k | 338 | The mission language, the CLI, the missions and the state machines. |
| [`arati_interfaces`](arati_interfaces) | — | — | The messages. Every command is one action (`Move`) and the vehicle's state one topic (`AratiState`); the other messages carry safety, localization, perception and link telemetry, and `Helm.srv` is the operator center's helm. The list is `src/arati_interfaces/CMakeLists.txt`. |
| [`arati_runtime`](arati_runtime) | 0.6k | — | How every node runs: executor and clean Ctrl-C, dying with the launch, `bringup.yaml` parameters and launch defaults, restarts, realtime priority. Imports nothing from Arati. |
| [`arati_batighor`](arati_batighor) | 0.3k | 15 | Batighor, the lighthouse: the operator center. Serves Lichtblick from Kutum, connected to the vehicle and opened on our layouts. |

Counts are non-test Python lines and `def test_` functions, measured 2026-11-06 (a
parametrized test counts once here; `pytest --collect-only` counts it per case).

## How to read these

Start with **`arati_manager`** if you want to know what happens when you type a command, or
**`arati_vision`** if you want to know what happens to a camera frame. `arati_control` is
where the two meet.

Two documents give the context these pages assume:

- [The Shift](The-Shift) — why the system is split between a board and a Pi.
- [Capability Map](Capability-Map) — what the whole thing can do, with evidence.


<!-- wiki:generated -->
---
*Edit this page here in the wiki: the edit is committed to [`.claude/context/packages/README.md`](https://github.com/Compasless/arati_ws/blob/main/.claude/context/packages/README.md), where the doc tests check it.*
