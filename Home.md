# Arati

<!-- wiki-head: generated, not saved -->
> 7 min read · 8 sections

<details><summary><b>On this page</b></summary>

- [The idea, in one picture](#the-idea-in-one-picture)
- [What is true, and how true](#what-is-true-and-how-true)
- [Pick a door](#pick-a-door)
- [Drive it](#drive-it)
- [What one command becomes](#what-one-command-becomes)
- [What keeps it from hurting someone](#what-keeps-it-from-hurting-someone)
- [What stands in the way](#what-stands-in-the-way)
- [How this wiki works](#how-this-wiki-works)

</details>

<!-- /wiki-head -->

![Arati, set as the title of a nautical chart: depth contours, a dive track from the gate to the octagon, and the hull at the end of it.](https://github.com/Compasless/arati_ws/blob/main/docs/imgs/arati-banner-light.png?raw=true)

**Arati is the brain of a small underwater robot.** It sees with a neural network on a chip
that does nothing else, decides what to do in a few lines of Python, and asks a control board
we wrote the firmware for to do it, five hundred times a second. This wiki explains how all of
that works and how to drive it. It also says how much of it is proven, because most of it is
not proven yet.

Arati is a [Compasless](https://github.com/Compasless) project: aerial, marine and ground robotics, by Fahim and Rakibul.

**Why Arati · আরতি.** In Satyajit Ray's *Mahanagar*, Arati carries a resignation letter to work
twice. The words on the page are the same; the second time, the decision is hers. Two of us knew
what it meant to leave on principle, and had to build the very thing that would have given us the
courage to begin. [The whole letter](Why-Arati-আরত).

> **Arati swims its own missions.** On 2026-12-14 the hull, the SROT board and Kutum went into a
> water polo pool in Bangladesh, driven by hand on ropes. On 2026-12-15 Arati's own missions drove
> it, four of them with the tether unplugged: dive, forward legs, 180 degree turns and a held depth,
> ended by the kill switch. They steered on depth, heading and a clock: **no vision, localization
> or position control has run in water**
> ([the session](SROT-board-integration)). Its predecessors competed at RoboSub 2025 and 2026 on another vehicle; what
> ran there and the evidence is in the water lineage (`docs/evidence/lineage.md`), and none of it
> carries over to code that has changed since. Everything else here was measured on a bench, on
> real footage from past competitions, or on the live board over a cable. Where a page says
> something works, it says *where* it worked. That habit is the most useful thing in this
> project, and the rest of this page explains why.

---

## The idea, in one picture

A robot that swims has two kinds of work, and they need different machines.

**Reflexes** are things like holding a heading, holding a depth, or catching a thruster that
has stalled. They must happen every 2 milliseconds, every time, and they cannot wait for a
computer that is busy thinking. They live on the **SROT board**, on a core that does nothing
else.

**Thinking** is things like *is that the gate?*, *how far have I come?* and *what next?* It
needs a camera, a neural network and time. It lives on a **Raspberry Pi 5 with a Hailo-8**.

```mermaid
flowchart LR
    subgraph THINK["Raspberry Pi 5 + Hailo-8 — thinking"]
        direction TB
        EYE["cameras<br/>newest frame wins"] --> NET["Hailo-8 detector<br/>what is that?"]
        NET --> MIS["your mission<br/>a Python script"]
        MIS --> MGR["auv_manager_node<br/>the only door to the board"]
    end
    subgraph REFLEX["SROT board — reflexes, 500 Hz"]
        direction TB
        CTRL["heading · depth · brakes"] --> MOT["thrusters"]
    end
    MGR <-->|"one USB-C cable<br/>MAVLink 2"| CTRL
```

The cable between them is the whole design. Everything on the left can crash and the right
still brakes. Only one program on the left is allowed to touch the cable at all, so a bug in a
mission cannot write a thruster command.

The split is a matter of clocks. Here is half a second of the vehicle, slowed tenfold, each
layer ticking at its real rate:

![Half a second of Arati, slowed tenfold: the board's control loop ticks 250 times, its link to the Pi 50, the forward camera 30, the detector 27, localisation 5, and the operator's state message once.](https://github.com/Compasless/arati_ws/blob/main/docs/imgs/layers-clock.svg?raw=true) [The Shift](The-Shift) tells this
story from first principles and assumes no background in robotics.

![The ESP32's two cores as orbits: core 1 runs sensors, control and the thrusters at 500 Hz; core 0 runs the link, the display, the radio and the SD card.](https://github.com/Compasless/arati_ws/blob/main/docs/imgs/readme/cores.webp?raw=true)

---

## What is true, and how true

Every claim in this project carries a label, and no page mixes them up:

| label | what it means |
|---|---|
| **BENCH** | seen working on the bench, on recorded footage, or on the live board |
| **BUILT** | written and tested, but never run on a swimming vehicle |
| **BLOCKED** | waiting on water, a firmware change or new hardware |
| **WATER** | proven with the vehicle in water. Five rows have it: holding level and heading, the seven-thruster mixing and the motor speed readings, from driving it by hand on 2026-12-14; and the board's moves and its depth hold, from Arati's own untethered missions on 2026-12-15. |

The [Capability Map](Capability-Map) puts a label and a piece of evidence
beside every capability. The [ledger of measurements](Measured-bars) holds every
threshold the code ships with, along with how it was measured, including the results we later
took back. A test compares the code's constants with the ledger, in both directions.

---

## Pick a door

| you are… | start with | then |
|---|---|---|
| **driving it** (pool day, the deck, a laptop and a cable) | [Pool day](Pool-day) | [Every launch switch](The-operator-runbook) · [Recording a run](Operator-tooling) |
| **writing a mission** | [The mission cookbook](Arati-Mission-Cookbook) | [The vision verbs](Command-reference) · [The client and the DSL](Mission-DSL-and-client-API) |
| **changing the code** | [Package index](The-packages) | [How the docs stay true](How-the-docs-stay-true) · [Every known defect](Bug-register) |
| **working on the firmware side** | [How the host drives the board](SROT-board-integration) | [The cross-repo contract](Cross-repo-contract) · [What we have asked for](Upstream-asks) |
| **just curious** | [The Shift](The-Shift) | [What owning the whole chain buys](What-owning-the-whole-chain-lets-us-do-that-nobody) · [the site](https://compasless.github.io/arati_ws/), where the explainers let you turn the knobs |

---

## Drive it

Most of Arati runs without the vehicle: the vision pipeline replays real footage, and the
missions run against the real mission language in the tests. Only the verbs need the board.

```bash
./build_arati.sh && source install/setup.bash

ros2 run arati_manager connect --watch        # everything the board says; no ROS graph needed
ros2 run arati_manager bringup_check   # grades every subsystem; exits non-zero on a fault

ros2 launch arati_manager bringup.launch.py vision:=true
ros2 run arati_planner arati arm
ros2 run arati_planner arati move_forward --duration 3 --gain 40
ros2 run arati_planner arati --help          # every verb, generated from one table
```

`connect` **looks**. `bringup_check` **decides**, and it is the one allowed to say no. If the
barometer is unhealthy, for example, the board will arm and then refuse to move, and this is
where you find that out instead of in the pool. Every verb, field and default is listed in
[the command reference](reference-commands), which is generated from the code, so it
cannot go stale.

### Configure it: one file

```yaml
# ~/arati/deck/bringup.yaml — every setting on the vehicle, in one place
vision: true                 # top level: the capability switches
nodes:                       # under nodes: any node parameter, by node name
  arati_manager:
    vision.kp_yaw: 80.0
launch:                      # under launch: each other launch file, by name
  video:
    fwd_video: /footage/gate.mp4
```

Every capability is a switch with a default we can defend. The expensive or unproven ones
(`vision`, `flow`, `retrodict`, the uplinks to the board) start **off**; the cheap ones the
filter leans on (`localization`, `lock`, `zupt`, `demand_aid`) start on. Bring the vehicle up
with the defaults, switch one thing on, and measure what it costs. Every default is listed in
[the command reference](reference-commands). If you misspell a key, the launch stops and names the closest real one. ROS on
its own would ignore the typo and run on the default, without a word.

### Tell it what to do

A mission is a Python script, not a state machine you have to draw:

```python
res = arati.vision.align('gate', lat=0, yaw=0, hold=2.0)
if not res.saw_target:       # never read x_px first: an absent value is NaN, not 0
    return search(arati)
arati.move_forward(duration=4, gain=40)
```

The vision verbs never raise an exception. They come back saying *how* they finished
(`ALIGNED`, `LOST`, `TIMEOUT`, `NO_CAMERA`, `ABORTED`, `DRIFTED`, `FAILED`, and for a
gate pass-through `ESTIMATED_CROSSING` or `COMMIT_UNVERIFIED`), so a mission
branches on what happened, not on a crash.

---

## What one command becomes

`arati move_forward 3 --gain 40` leaves the Pi as one MAVLink 2 frame, 44 bytes long:

![The 44-byte MAVLink 2 frame for move_forward, one cell per byte: the verb and its tag, who is speaking and who is listening, and what each field means.](https://github.com/Compasless/arati_ws/blob/main/docs/imgs/readme/wire-frame.webp?raw=true)

And this is what a run looks like from the inside: what it sees, what it believes, and what
it is doing, all on one clock.

![Three panes on one clock: the forward camera with a detection and its lock rung, the course as the vehicle believes it with its uncertainty, and the verb in flight with the run budget.](https://github.com/Compasless/arati_ws/blob/main/docs/imgs/readme/brain-run.webp?raw=true)

---

## What keeps it from hurting someone

A thruster can take a finger off, so safety comes before everything else on this page. These
are the states the vehicle can be in, and the paths that always lead back to safe:

```mermaid
stateDiagram-v2
    [*] --> DISARMED
    DISARMED --> CHECKING: arm requested
    CHECKING --> DISARMED: firmware too old, or barometer unhealthy — refused
    CHECKING --> ARMED: every gate passes
    ARMED --> MOVING: a verb runs
    MOVING --> ARMED: the board reports it done
    MOVING --> SURFACING: leak · low battery · cable silent 5 s
    SURFACING --> DISARMED: surfaced and idle
    ARMED --> DISARMED: Ctrl-C, stop or disarm — always allowed
```

The board surfaces by itself, with or without the Pi. On top of that there is a chain of
checks, and each kind of failure is caught by one link in it, starting with a human on the
kill switch. The rules behind it are written out in
[the README](https://github.com/Compasless/arati_ws/blob/main/README.md#what-keeps-it-from-hurting-someone).

![The safety chain: links from the kill switch to "absence is not zero", with a failure traced to the link that catches it.](https://github.com/Compasless/arati_ws/blob/main/docs/imgs/readme/safety-chain.webp?raw=true)

The rule at the end of the chain causes the most trouble in practice: **a missing number is
shown as `--`, never as `0.0`.** A depth of zero and an unknown depth mean very different
things for a robot underwater.

---

## What stands in the way

![The blockers, each keyed by what can clear it: water or hardware.](https://github.com/Compasless/arati_ws/blob/main/docs/imgs/readme/blockers.webp?raw=true)

None of the blockers can be cleared at a desk. The [Roadmap](ROADMAP)
says where things stand. [What water has to decide](First-pool-day)
lists, in order, what the first pool session must prove.

---

## How this wiki works

This wiki is the place to read and edit the docs. Each page is also a file in
[the repository](https://github.com/Compasless/arati_ws), because the tests that keep the docs
honest run on files:

```mermaid
flowchart LR
    W["you edit a page<br/>here in the wiki"] --> G{"the doc tests<br/>every link · every number"}
    G -->|pass| M["committed to main<br/>under your name"]
    G -->|fail| B["a branch, and<br/>a note on what failed"]
    C["a code change<br/>pushed to main"] --> R["the wiki is rebuilt<br/>from the files"]
```

So a link to a page that does not exist, or a number the code no longer uses, cannot quietly
land. [How the docs stay true](How-the-docs-stay-true) explains the machinery.

**[Read the whole book →](The-Arati-book)** It has every chapter in reading order, from why
the vehicle is built this way to every defect we have found. The sidebar holds the same book,
one part at a time.


<!-- wiki:generated -->
---
*Edit this page here in the wiki: the edit is committed to [`.claude/context/wiki/Home.md`](https://github.com/Compasless/arati_ws/blob/main/.claude/context/wiki/Home.md), where the doc tests check it.*
