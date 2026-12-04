### [Mongla](Home) · [the book](The-Mongla-book)

<details><summary><b>Part I — Why this exists</b></summary>

- [The Shift](The-Shift)
- [Capability Map](Capability-Map)
- [What owning the whole chain lets us do that nobody else can](What-owning-the-whole-chain-lets-us-do-that-nobody)
- [ROADMAP — the one place for where Mongla is headed and what is left](ROADMAP)

</details>

<details><summary><b>Part II — The machine</b></summary>

- [Vehicle spec — what is actually fitted](Vehicle-spec)
- [The srot board / Hengla firmware — architecture, why it is built this way, and where we disagree](The-srot-board-Hengla-firmware)
- [The SROT board, read end to end — and what it means for `mongla_ws`](The-SROT-board-read-end-to-end)
- [SROT board integration — how the host drives Hengla](SROT-board-integration)
- [Firmware revisions — what each Hengla behaviour revision changed for this host](Firmware-revisions)
- [Cross-repo contract — mongla_ws ↔ SROT ↔ Bondor](Cross-repo-contract)
- [The Pi↔SROT vision/control split](The-Pi-SROT-vision-control-split)
- [System harmony — the four rules, the timing budget, and the settled negatives](System-harmony)
- [Kutum — the compute module](Kutum-the-compute-module)
- [The Pi + AI HAT+ vision box — the measurement that chose the companion](The-Pi-+-AI-HAT+-vision-box)

</details>

<details><summary><b>Part III — Seeing</b></summary>

- [Vision Architecture (`mongla_vision`)](Vision-Architecture-mongla_vision)
- [The Hailo-8 pipeline, measured — the CUDA-equivalent reference we never wrote](The-Hailo-8-pipeline-measured)
- [The Hailo-8 frontier — what is left in the chip, and what we owe the people who use it next](The-Hailo-8-frontier)
- [The model pipeline, from footage to the chip](The-model-pipeline-from-footage-to-the-chip)
- [Underwater computer vision, from 55 GB of our own data](Underwater-computer-vision-from-55-GB-of-our-own)
- [Cameras and calibration — what the field knows, and what we measured](Cameras-and-calibration)
- [Monochrome vs colour — the camera decision, settled on pixels](Monochrome-vs-colour)
- [Camera latency: the queue, and why the standard fix does not work](Camera-latency)
- [Never losing the lock: what was measured, and what it changed](Never-losing-the-lock)
- [Never losing the target — the research arsenal](Never-losing-the-target)
- [The ladder register — everything built, and whether it actually runs](The-ladder-register)
- [Downward camera — the axis flip, explained once and for all](Downward-camera)
- [tau = scale ÷ expansion rate — the plan](tau-scale-expansion-rate)
- [Two cameras on one vehicle](Two-cameras-on-one-vehicle)
- [Four cameras on Kutum: the DECXIN manuals, the wiring and the load](Four-cameras-on-Kutum)
- [The vision→control pipeline: what is verified, and what could still bite](The-vision-control-pipeline)
- [Video-File Testing Guide](Video-File-Testing-Guide)
- [The vision subsystem — what to add, what to fix, what to stop](The-vision-subsystem)
- [The machine-vision pipeline — raw video to a model on the vehicle, and every control over it during a run](The-machine-vision-pipeline)

</details>

<details><summary><b>Part IV — Deciding</b></summary>

- [Command reference — every verb on `/mongla/move`](Command-reference)
- [Mission DSL and client API](Mission-DSL-and-client-API)
- [Vision verb results, mid-hold fire & live feedback](Vision-verb-results-mid-hold-fire-&-live-feedback)
- [Precision terminal alignment — hold steady & don't miss the hole](Precision-terminal-alignment)
- [`mongla.detected()` paradigm — complete reference](mongla.detected-paradigm)
- [Mongla Mission Cookbook](Mongla-Mission-Cookbook)
- [The course file — the venue in one place](The-course-file)
- [The verbs the board could give us, and has not yet](The-verbs-the-board-could-give-us-and-has-not-yet)
- [SAUVC controls ledger — each leg, its call, and what proves it](SAUVC-controls-ledger)

</details>

<details><summary><b>Part V — Running it</b></summary>

- [The operator runbook — every command, verified](The-operator-runbook)
- [First pool day — what to verify, in order](First-pool-day)
- [Pool day](Pool-day)
- [The first swim — control only, as a script](The-first-swim)
- [Round 4a — the identification pool day, as a script](Round-4a-the-identification-pool-day-as-a-script)
- [Environment traps — dependency pitfalls that take down the vision launch](Environment-traps)
- [Ground-station remote access — drive the Pi without a remote desktop](Ground-station-remote-access)
- [Operator tooling — Foxglove, rosbag record/replay, scorecards](Operator-tooling)
- [Batighor, view by view — what the operator sees](Batighor-view-by-view)
- [ROS 2 conventions — the surface and the coding standards](ROS-2-conventions)

</details>

<details><summary><b>Part VI — Reference</b></summary>

- [Command reference — generated from the code](reference-commands)
- [The packages](The-packages)
- [How the docs stay true — the wiki, the files, and the guards](How-the-docs-stay-true)

</details>

<details><summary><b>Part VII — The record</b></summary>

- [Measured bars — every number the stack ships, and what measured it](Measured-bars)
- [Bug register — every defect in mongla_ws, open and fixed](Bug-register)
- [Upstream asks — `mongla_ws` → `srot-control-board`](Upstream-asks)
- [Read coverage of the SROT / Hengla / Bondor repos](Read-coverage-of-the-SROT-Hengla-Bondor-repos)

</details>

<details><summary><b>Part VIII — Against the world</b></summary>

- [The verdict — Mongla against the world, in one document](The-verdict)
- [Against the world — how Mongla compares to the best work there is](Against-the-world)
- [Control, against the world](Control-against-the-world)
- [Vision, against the world](Vision-against-the-world)
- [Localization, against the world](Localization-against-the-world)
- [Planning, the DSL and the mission executive, against the world](Planning-the-DSL-and-the-mission-executive-against)
- [The gap ledger — every move, ranked](The-gap-ledger)

</details>

<details><summary><b>Part IX — The workbench</b></summary>

- [The workbench — what is being measured, and what it said](The-workbench)
- [Bench — everything provable without water](Bench-everything-provable-without-water)
- [Pool — one section per session, agenda written before travel](Pool-one-section-per-session-agenda-written-before)
- [Research owed — the questions the sweeps could not answer](Research-owed)

</details>

<details><summary><b>Appendix — Elsewhere</b></summary>

- [RoboSub Team Intelligence — Mongla Vision Roadmap](RoboSub-Team-Intelligence)
- [Bumblebee — RoboSub 2025 (1st Place)](Bumblebee)
- [Future TODO -- shrink `commands.py` registry](Future-TODO)

</details>
