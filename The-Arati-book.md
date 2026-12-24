# The Arati book

<!-- wiki-head: generated, not saved -->
> 5 min read · 10 sections

<details><summary><b>On this page</b></summary>

- [Part I — Why this exists](#part-i--why-this-exists)
- [Part II — The machine](#part-ii--the-machine)
- [Part III — Seeing](#part-iii--seeing)
- [Part IV — Deciding](#part-iv--deciding)
- [Part V — Running it](#part-v--running-it)
- [Part VI — Reference](#part-vi--reference)
- [Part VII — The record](#part-vii--the-record)
- [Part VIII — Against the world](#part-viii--against-the-world)
- [Part IX — The workbench](#part-ix--the-workbench)
- [Appendix — Elsewhere](#appendix--elsewhere)

</details>

<!-- /wiki-head -->

Every chapter of Arati's documentation, in the order a newcomer should read it. It starts
with why the vehicle is built the way it is, then goes through the machine, how it sees, how it
decides and how to run it, and ends with the record of what we measured and got wrong. New
here? Read [the front page](Home) first; it covers the whole thing in pictures.

Two rules hold throughout. The code beats the docs, and a measurement beats both, so every
threshold the code ships with is in [the ledger](Measured-bars), with how it was measured.
Each chapter's name here is its own first heading, so this page cannot describe a chapter as
something it is not.

**Read and edit it in [the wiki](https://github.com/Compasless/arati_ws/wiki).** An edit made there
is committed back to the file here, where the doc tests run ([how](How-the-docs-stay-true)).
A new page written in the wiki lands in `wiki/`. Add it to this contents page, or the tests
fail on a page nobody can reach.

The earlier stack (Pixhawk / ArduSub, the Jetson, the simulator) is not documented here. It
lives, whole, at the tag `last-with-pixhawk-and-sim`.

## Part I — Why this exists

[Why Arati · আরতি](Why-Arati-আরত) comes before the book: the name, and the two
engineers who began again.

1. [The Shift](The-Shift)
2. [Capability Map](Capability-Map)
3. [What owning the whole chain lets us do that nobody else can](What-owning-the-whole-chain-lets-us-do-that-nobody)
4. [ROADMAP — the one place for where Arati is headed and what is left](ROADMAP)

## Part II — The machine

5. [Vehicle spec — what is actually fitted](Vehicle-spec)
6. [The srot board / Hengla firmware — architecture, why it is built this way, and where we disagree](The-srot-board-Hengla-firmware)
7. [The SROT board, read end to end — and what it means for `arati_ws`](The-SROT-board-read-end-to-end)
8. [SROT board integration — how the host drives Hengla](SROT-board-integration)
   - [SROT power subsystem — Hall switch and battery telemetry](SROT-power-subsystem)
9. [Firmware revisions — what each Hengla behaviour revision changed for this host](Firmware-revisions)
10. [Cross-repo contract — arati_ws ↔ SROT ↔ Bondor](Cross-repo-contract)
11. [The Pi↔SROT vision/control split](The-Pi-SROT-vision-control-split)
12. [System harmony — the four rules, the timing budget, and the settled negatives](System-harmony)
13. [Kutum — the compute module](Kutum-the-compute-module)
14. [The Pi + AI HAT+ vision box — the measurement that chose the companion](The-Pi-+-AI-HAT+-vision-box)

## Part III — Seeing

15. [Vision Architecture (`arati_vision`)](Vision-Architecture-arati_vision)
16. [The Hailo-8 pipeline, measured — the CUDA-equivalent reference we never wrote](The-Hailo-8-pipeline-measured)
17. [The Hailo-8 frontier — what is left in the chip, and what we owe the people who use it next](The-Hailo-8-frontier)
18. [The model pipeline, from footage to the chip](The-model-pipeline-from-footage-to-the-chip)
18a. [The data library: every pool since 2023, and how to reach it](The-data-library)
19. [Underwater computer vision, from 55 GB of our own data](Underwater-computer-vision-from-55-GB-of-our-own)
20. [Cameras and calibration — what the field knows, and what we measured](Cameras-and-calibration)
21. [Monochrome vs colour — the camera decision, settled on pixels](Monochrome-vs-colour)
22. [Camera latency: the queue, and why the standard fix does not work](Camera-latency)
23. [Never losing the lock: what was measured, and what it changed](Never-losing-the-lock)
24. [Never losing the target — the research arsenal](Never-losing-the-target)
25. [The ladder register — everything built, and whether it actually runs](The-ladder-register)
26. [Downward camera — the axis flip, explained once and for all](Downward-camera)
26a. [Bottom tracking: the downward camera as Arati's distance and path sensor](Bottom-tracking)
27. [tau = scale ÷ expansion rate — the plan](tau-scale-expansion-rate)
28. [Two cameras on one vehicle](Two-cameras-on-one-vehicle)
29. [Four cameras on Kutum: the DECXIN manuals, the wiring and the load](Four-cameras-on-Kutum)
30. [The vision→control pipeline: what is verified, and what could still bite](The-vision-control-pipeline)
31. [Video-File Testing Guide](Video-File-Testing-Guide)
32. [The vision subsystem — what to add, what to fix, what to stop](The-vision-subsystem)
33. [The machine-vision pipeline — raw video to a model on the vehicle, and every control over it during a run](The-machine-vision-pipeline)

## Part IV — Deciding

34. [Command reference — every verb on `/arati/move`](Command-reference)
35. [Mission DSL and client API](Mission-DSL-and-client-API)
36. [Vision verb results, mid-hold fire & live feedback](Vision-verb-results-mid-hold-fire-&-live-feedback)
37. [Precision terminal alignment — hold steady & don't miss the hole](Precision-terminal-alignment)
38. [`arati.detected()` paradigm — complete reference](arati.detected-paradigm)
39. [Arati Mission Cookbook](Arati-Mission-Cookbook)
40. [The course file — the venue in one place](The-course-file)
41. [The verbs the board could give us, and has not yet](The-verbs-the-board-could-give-us-and-has-not-yet)
42. [SAUVC controls ledger — each leg, its call, and what proves it](SAUVC-controls-ledger)

## Part V — Running it

43. [The operator runbook — every command, verified](The-operator-runbook)
44. [First pool day — what to verify, in order](First-pool-day)
   - [The water-test loop — how a pool day becomes bars, defaults and the next plan](The-water-test-loop)
45. [Pool day](Pool-day)
46. [The first swim — control only, as a script](The-first-swim)
47. [Round 4a — the identification pool day, as a script](Round-4a-the-identification-pool-day-as-a-script)
48. [Environment traps — dependency pitfalls that take down the vision launch](Environment-traps)
49. [Ground-station remote access — drive the Pi without a remote desktop](Ground-station-remote-access)
50. [Operator tooling — Foxglove, rosbag record/replay, scorecards](Operator-tooling)
51. [Batighor, view by view — what the operator sees](Batighor-view-by-view)
52. [ROS 2 conventions — the surface and the coding standards](ROS-2-conventions)

## Part VI — Reference

53. [Command reference — generated from the code](reference-commands)
54. [The packages](The-packages)
55. [How the docs stay true — the wiki, the files, and the guards](How-the-docs-stay-true)

## Part VII — The record

56. [Measured bars — every number the stack ships, and what measured it](Measured-bars)
57. [Bug register — every defect in arati_ws, open and fixed](Bug-register)
58. [Upstream asks — `arati_ws` → `srot-control-board`](Upstream-asks)
59. [Read coverage of the SROT / Hengla / Bondor repos](Read-coverage-of-the-SROT-Hengla-Bondor-repos)

## Part VIII — Against the world

60. [The verdict — Arati against the world, in one document](The-verdict)
61. [Against the world — how Arati compares to the best work there is](Against-the-world)
62. [Control, against the world](Control-against-the-world)
63. [Vision, against the world](Vision-against-the-world)
64. [Localization, against the world](Localization-against-the-world)
65. [Planning, the DSL and the mission executive, against the world](Planning-the-DSL-and-the-mission-executive-against)
66. [The gap ledger — every move, ranked](The-gap-ledger)

## Part IX — The workbench

67. [The workbench — what is being measured, and what it said](The-workbench)
68. [Bench — everything provable without water](Bench-everything-provable-without-water)
69. [Pool — one section per session, agenda written before travel](Pool-one-section-per-session-agenda-written-before)
70. [Research owed — the questions the sweeps could not answer](Research-owed)

## Appendix — Elsewhere

71. [RoboSub Team Intelligence — Arati Vision Roadmap](RoboSub-Team-Intelligence)
72. [Bumblebee — RoboSub 2025 (1st Place)](Bumblebee)
73. [Future TODO -- shrink `commands.py` registry](Future-TODO)


<!-- wiki:generated -->
---
*Edit this page here in the wiki: the edit is committed to [`.claude/context/README.md`](https://github.com/Compasless/arati_ws/blob/main/.claude/context/README.md), where the doc tests check it.*
