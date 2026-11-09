# The Mongla book

Every chapter of Mongla's documentation, in the order a newcomer should read it. It starts
with why the vehicle is built the way it is, then goes through the machine, how it sees, how it
decides and how to run it, and ends with the record of what we measured and got wrong. New
here? Read [the front page](Home) first; it covers the whole thing in pictures.

Two rules hold throughout. The code beats the docs, and a measurement beats both, so every
threshold the code ships with is in [the ledger](Measured-bars), with how it was measured.
Each chapter's name here is its own first heading, so this page cannot describe a chapter as
something it is not.

**Read and edit it in [the wiki](https://github.com/fh1m/mongla_ws/wiki).** An edit made there
is committed back to the file here, where the doc tests run ([how](How-the-docs-stay-true)).
A new page written in the wiki lands in `wiki/`. Add it to this contents page, or the tests
fail on a page nobody can reach.

The earlier stack (Pixhawk / ArduSub, the Jetson, the simulator) is not documented here. It
lives, whole, at the tag `last-with-pixhawk-and-sim`.

## Part I — Why this exists

1. [The Shift](The-Shift)
2. [Capability Map](Capability-Map)
3. [What owning the whole chain lets us do that nobody else can](What-owning-the-whole-chain-lets-us-do-that-nobody)
4. [ROADMAP — the one place for where Mongla is headed and what is left](ROADMAP)

## Part II — The machine

5. [Vehicle spec — what is actually fitted](Vehicle-spec)
6. [The srot board / Hengla firmware — architecture, why it is built this way, and where we disagree](The-srot-board-Hengla-firmware)
7. [The SROT board, read end to end — and what it means for `mongla_ws`](The-SROT-board-read-end-to-end)
8. [SROT board integration — how the host drives Hengla](SROT-board-integration)
9. [Firmware revisions — what each Hengla behaviour revision changed for this host](Firmware-revisions)
10. [Cross-repo contract — mongla_ws ↔ SROT ↔ Bondor](Cross-repo-contract)
11. [The Pi↔SROT vision/control split](The-Pi-SROT-vision-control-split)
12. [System harmony — the four rules, the timing budget, and the settled negatives](System-harmony)
13. [Kutum — the compute module](Kutum-the-compute-module)
14. [The Pi + AI HAT+ vision box — the measurement that chose the companion](The-Pi-+-AI-HAT+-vision-box)

## Part III — Seeing

15. [Vision Architecture (`mongla_vision`)](Vision-Architecture-mongla_vision)
16. [The Hailo-8 pipeline, measured — the CUDA-equivalent reference we never wrote](The-Hailo-8-pipeline-measured)
17. [Underwater computer vision, from 55 GB of our own data](Underwater-computer-vision-from-55-GB-of-our-own)
18. [Cameras and calibration — what the field knows, and what we measured](Cameras-and-calibration)
19. [Monochrome vs colour — the camera decision, settled on pixels](Monochrome-vs-colour)
20. [Camera latency: the queue, and why the standard fix does not work](Camera-latency)
21. [Never losing the lock: what was measured, and what it changed](Never-losing-the-lock)
22. [Never losing the target — the research arsenal](Never-losing-the-target)
23. [The ladder register — everything built, and whether it actually runs](The-ladder-register)
24. [Downward camera — the axis flip, explained once and for all](Downward-camera)
25. [Depth Estimation (`mongla_vision/depth`)](Depth-Estimation-mongla_vision-depth)
26. [tau = scale ÷ expansion rate — the plan](tau-scale-expansion-rate)
27. [Two cameras on one vehicle](Two-cameras-on-one-vehicle)
28. [The vision→control pipeline: what is verified, and what could still bite](The-vision-control-pipeline)
29. [Video-File Testing Guide](Video-File-Testing-Guide)
30. [The vision subsystem — what to add, what to fix, what to stop](The-vision-subsystem)

## Part IV — Deciding

31. [Command reference — every verb on `/mongla/move`](Command-reference)
32. [Mission DSL and client API](Mission-DSL-and-client-API)
33. [Vision verb results, mid-hold fire & live feedback](Vision-verb-results-mid-hold-fire-&-live-feedback)
34. [Precision terminal alignment — hold steady & don't miss the hole](Precision-terminal-alignment)
35. [`mongla.detected()` paradigm — complete reference](mongla.detected-paradigm)
36. [Mongla Mission Cookbook](Mongla-Mission-Cookbook)
37. [The verbs the board could give us, and has not yet](The-verbs-the-board-could-give-us-and-has-not-yet)

## Part V — Running it

38. [The operator runbook — every command, verified](The-operator-runbook)
39. [First pool day — what to verify, in order](First-pool-day)
40. [Pool day](Pool-day)
41. [The first swim — control only, as a script](The-first-swim)
42. [Round 4a — the identification pool day, as a script](Round-4a-the-identification-pool-day-as-a-script)
43. [Environment traps — dependency pitfalls that take down the vision launch](Environment-traps)
44. [Ground-station remote access — drive the Pi without a remote desktop](Ground-station-remote-access)
45. [Operator tooling — Foxglove, rosbag record/replay, scorecards](Operator-tooling)
46. [ROS 2 conventions — the surface and the coding standards](ROS-2-conventions)

## Part VI — Reference

47. [Command reference — generated from the code](reference-commands)
48. [The packages](The-packages)
49. [How the docs stay true — the wiki, the files, and the guards](How-the-docs-stay-true)

## Part VII — The record

50. [Measured bars — every number the stack ships, and what measured it](Measured-bars)
51. [Bug register — every defect in mongla_ws, open and fixed](Bug-register)
52. [Upstream asks — `mongla_ws` → `srot-control-board`](Upstream-asks)
53. [Read coverage of the SROT / Hengla / Bondor repos](Read-coverage-of-the-SROT-Hengla-Bondor-repos)

## Part VIII — Against the world

54. [The verdict — Mongla against the world, in one document](The-verdict)
55. [Against the world — how Mongla compares to the best work there is](Against-the-world)
56. [Control, against the world](Control-against-the-world)
57. [Vision, against the world](Vision-against-the-world)
58. [Localization, against the world](Localization-against-the-world)
59. [Planning, the DSL and the mission executive, against the world](Planning-the-DSL-and-the-mission-executive-against)
60. [The gap ledger — every move, ranked](The-gap-ledger)

## Part IX — The workbench

61. [The workbench — what is being measured, and what it said](The-workbench)
62. [Bench — everything provable without water](Bench-everything-provable-without-water)
63. [Pool — one section per session, agenda written before travel](Pool-one-section-per-session-agenda-written-before)
64. [Research owed — the questions the sweeps could not answer](Research-owed)

## Appendix — Elsewhere

65. [RoboSub Team Intelligence — Mongla Vision Roadmap](RoboSub-Team-Intelligence)
66. [Bumblebee — RoboSub 2025 (1st Place)](Bumblebee)
67. [Future TODO -- shrink `commands.py` registry](Future-TODO)


<!-- wiki:generated -->
---
*Edit this page here in the wiki: the edit is committed to [`.claude/context/README.md`](https://github.com/fh1m/mongla_ws/blob/main/.claude/context/README.md), where the doc tests check it.*
