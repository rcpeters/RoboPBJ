# Prompt: RoboPBJ — Progressive Multi-Arm Sandwich Assembly Line (PB&J → Deli, Wraps & Grilled)

## Original Prompt

Create an architecture document for a sandwich assembly line using 8 different robotic arms. The first section should explain why 8 robotic arms controlled in the typical way can't work in the same workspace. The next section should propose a classic robotics assembly line architecture using a linear conveyor belt with indexing. The section after that should describe a new architecture in which 8 arms are all at a single table, operating only within virtually assigned workspaces so that only 4 arms can be active at a time; any inactive arms are parked and not involved in planning, deadlock, or physical self-occlusion. Finally, the last section should present a third alternative where 3 arms share a single workspace, each with tool-changing abilities and 4 different end-effectors. For all three architectures, use ROS 2, Gemini Robotics ER2 and ctrlX CORE (PLC), explain how safety, orchestration, and inverse kinematics work, and highlight how Gemini Robotics can reason through different outcomes and adapt dynamically.

> **Scope Generalization Note (RoboPBJ):** The refined specification below preserves all original architectural constraints while generalizing the mission into a phased progression: **Phase 1 — PB&J (MVP / baseline surrogate)**, followed by **Phase 2 — Cold Deli Sandwiches**, **Phase 3 — Wraps**, and **Phase 4 — Grilled Sandwiches / Paninis & Melts**.

---

## Refined Prompt

### Role & Objective

Act as a **Principal Robotics Systems Architect** specializing in multi-arm manipulation, industrial ROS 2 automation, functional safety engineering, and embodied AI.

Your task is to author a comprehensive, implementation-grade **Systems Architecture Document** for **RoboPBJ**—a progressive, high-mix automated sandwich assembly cell powered by **ROS 2**, **Google DeepMind's Gemini Robotics ER 2** (Embodied Reasoning 2), and **Bosch Rexroth `ctrlX CORE` (PLC) + `ctrlX SAFETY`**. The mission starts with **PB&J** as the Phase 1 baseline and generalizes cleanly across **deli sandwiches, wraps, and grilled items (paninis/melts)**. The document must first explain why naively operating 8 robotic arms concurrently in a single shared workspace fails, and then propose, specify, and compare **three distinct, viable multi-arm architectures** that solve that problem in fundamentally different ways.

Write the deliverable as rigorous engineering documentation—clear, concrete, free of hand-waving, and explicitly separating **probabilistic Vision-Language Model (VLM) embodied reasoning**, **ROS 2 robotics orchestration & motion planning**, **deterministic `ctrlX CORE` PLC/EtherCAT automation**, and **certified `ctrlX SAFETY` (FSoE) functional safety**.

---

### System Context & Shared Baseline Assumptions

#### Phased Menu Progression
Specify how each architecture supports the progression from a simple baseline to full multi-format complexity:

1. **Phase 1 — PB&J (MVP / Baseline Surrogate):** Fragile bread slices, dual viscous spreads (high-viscosity peanut butter + slippery jelly) requiring force-compliant spreading and tip-wipe discipline, strict **peanut-allergen isolation**, alignment, cutting, and visual QA.
2. **Phase 2 — Cold Deli Sandwiches:** Full multi-stage precedence (up to 8 stages) with heterogeneous soft, slippery, and irregular layers (sliced meats, tacky cheese, curled/wet produce) and stack-stability reasoning.
3. **Phase 3 — Wraps:** Deformable-sheet (tortilla) handling and **bimanual / coordinated fold-tuck-roll** manipulation without tearing, wrinkling, spilling fillings, or self-occlusion.
4. **Phase 4 — Grilled / Paninis & Melts:** Exterior butter/oil prep, hot press/griddle load & unload, **asynchronous dwell-time scheduling** (multi-minute cook cycles that break rigid linear takt times), steam/heat-shimmer vision interference, and thermal safety interlocks.

#### Generalized 8-Stage Assembly Workflow
All three architectures must execute the same unified **8-stage pipeline**—where PB&J runs a compact subset (stages 1, 2, 6, 7 [cut only], 8) and deli, wraps, and grilled items exercise the full set:

1. **Base Substrate Placement** — Pick and orient bottom bread slice/roll or flat tortilla (variable thickness, crust asymmetry, crumb fragility, sheet curl).
2. **Viscous Spreads & Condiments** — Deposit, spread, and wipe cleanly within boundaries (PB & jelly in Phase 1; deli sauces, mustard/mayo, or exterior butter/oil in Phases 2–4).
3. **Protein Layering** — Pick and drape thin, slippery, or overlapping sliced meats/plant proteins *(bypassed for PB&J)*.
4. **Cheese Placement** — Separate and place pliable, mildly tacky cheese slices *(bypassed for PB&J)*.
5. **Fresh / Wet Produce Layering** — Handle non-rigid, irregular produce (e.g., curled lettuce, slippery tomato slices, loose pickles/onions) *(bypassed for PB&J)*.
6. **Closing / Shaping & Alignment** — Cap top bread without crushing lower layers, **or** execute bimanual **fold-tuck-roll** closing for wraps.
7. **Thermal Finishing & Cutting / Pressing** — Optional hot press/griddle dwell (paninis/melts, with asynchronous cook timers), followed by pressing, bisecting, or scoring cleanly.
8. **Visual QA Inspection, Pick & Packaging Handoff** — Verify spread coverage, stack/fold integrity, melt/sear quality, order compliance, and allergen integrity before transfer to wrapping/output.

#### Shared Technology Stack (Required Across All Three Architectures)

All three architectures share a clean **4-layer control stack**:

- **Gemini Robotics ER 2 (Embodied Reasoning Brain):** Used across all three architectures as the high-level embodied reasoning, spatial understanding, and dynamic supervision layer—leveraging its multimodal video/image/text inputs, continuous **"think-and-act"** architecture (reasoning about upcoming steps while physical execution proceeds), multi-view spatial and temporal grounding (2D/3D target keypoints, bounding boxes, progress monitoring), **multi-robot coordination**, and **agentic tool calling** to invoke ROS 2 actions/services or lower-level manipulation policies.
  - **Architectural Boundary Rule:** Clearly note that Gemini Robotics ER 2 acts as an advisory semantic planner, monitor, and adaptive supervisor—*never* as a hard real-time servo controller, deterministic PLC sequencer, or safety-rated interlock.
- **ROS 2 Software & Control Stack (Companion Edge/GPU IPC):** ROS 2 (e.g., Jazzy Jalisco or Humble Hawksbill), `ros2_control` for deterministic robotic-arm hardware abstraction and joint/trajectory controllers, **MoveIt 2** for kinematics and collision-aware motion planning, **TF2** for coordinate frame trees, **BehaviorTree.CPP** (or an equivalent structured task executive) for execution management, explicit **DDS QoS profiles** isolating hard real-time control loops from high-bandwidth perception and cloud/edge AI inference, and a **`ctrlX Data Layer` bridge client** exchanging deterministic I/O, interlock, conveyor, press, and zone-state signals with `ctrlX CORE`.
- **`ctrlX CORE` Industrial PLC & Data Layer Hub:** Runs **`ctrlX OS`** (`PREEMPT_RT` Linux + Ubuntu Core Snap app modularity, IEC 62443-4-2 security baseline) and **`ctrlX PLC`** (IEC 61131-3) as the deterministic **EtherCAT master** controlling cell peripherals (conveyor indexing drives, hot press/grill temperature PID & asynchronous dwell timers, ATC pneumatic valves/seat sensors, bin/presence I/O, and deterministic zone-lock gating), exposing real-time and non-real-time machine state to ROS 2 over the **`ctrlX Data Layer`**.
- **`ctrlX SAFETY` (SAFEX-C / FSoE — Certified Functional Safety):** Independent certified safety controller communicating over **FSoE (FailSafe over EtherCAT)** and **SafeMotion** to enforce E-stops, light curtains, safe-position monitoring, ATC latch/blade interlocks, and thermal/press pinch interlocks. Strictly isolated: neither Gemini Robotics ER 2 nor non-safe ROS 2 or `ctrlX CORE` PLC logic can bypass, override, or silence it.

---

### Required Document Structure

Produce the Systems Architecture Document with the following **five major sections**:

#### Section 1: Why Naive 8-Arm Shared-Workspace Control Fails

Provide a rigorous mathematical, algorithmic, and operational analysis explaining why controlling **8 robotic arms concurrently in a single shared workspace** using conventional coupled multi-arm control breaks down in practice:

1. **Combinatorial Configuration-Space (C-Space) Explosion:** Analyze the composite state space of 8 arms × 6–7 DoFs (~48–56+ joint DoFs) and explain why centralized, coupled collision-free motion planning becomes computationally intractable under real-time food-service takt-time constraints.
2. **Collision Congestion, Livelock & Kinematic Deadlock:** Explain how overlapping reach envelopes cause arms to repeatedly yield, oscillate, or enter mutually blocking states (deadlock/livelock) when competing for shared central volumes above the sandwich.
3. **Physical Self-Occlusion & Visual Occlusion:** Distinguish between:
   - *Physical self-occlusion:* Arms, wrists, hoses, and end-effectors physically obstructing other arms' approach/retract corridors.
   - *Visual occlusion:* Arms and end-effectors blocking overhead and angled RGB-D cameras needed by both classical perception and Gemini Robotics ER 2 for closed-loop visual grounding.
4. **Control Determinism, Jitter & Safety Coupling:** Show how worst-case replanning spikes introduce unbounded cycle-time jitter, complicate safety-rated stopping distances and collision boundaries, and amplify hygienic/allergen cross-contamination risk inside one crowded volume.

Include a diagram illustrating overlapping reach envelopes, camera sightline blockage, and a representative deadlock cycle.

---

#### Section 2: Architecture 1 — Classic Linear Indexing Conveyor Assembly Line (8 Arms)

Design a traditional industrial assembly line featuring **8 robotic arms arranged linearly along an indexing conveyor belt**, with each arm assigned a dedicated assembly station and physically decoupled (or minimally overlapping) work envelope.

Address:
- Physical cell topology, station sequence, and conveyor mechanics (compare **stop-and-index** vs. **encoder-synchronized continuous conveyor tracking**, recommending a primary approach with justification), with **`ctrlX CORE`** driving EtherCAT stop-and-index conveyor drives, station presence sensors, and hot-press dwell timers exposed via **`ctrlX Data Layer`**.
- Takt-time balancing across heterogeneous station durations, **station bypass for PB&J**, bimanual **wrap** handling on a linear line, and how rigid stop-and-index takt times handle (or buffer via off-belt/parallel press lanes around) **asynchronous multi-minute grill dwell times**.
- Trade-offs in floor footprint, mechanical cabling, sanitation washdown zones, throughput ceiling, and menu reconfigurability.
- **All five mandatory cross-cutting deep dives** specified below.

---

#### Section 3: Architecture 2 — Single-Table Virtual-Workspace Time-Division Architecture (8 Arms, Max 4 Active)

Design a compact, non-conveyor architecture where **all 8 robotic arms are mounted around a single assembly table**, but operate strictly inside **virtually assigned workspaces** (dynamically allocated spatial volume reservations / mutex zones).

Enforce the following **hard architectural invariants**:
- **Maximum Active Concurrency = 4:** At any instant, **at most 4 of the 8 arms** may be active and occupying/traversing the shared assembly envelope.
- **Deterministic Parking of Inactive Arms:** All remaining **inactive arms (at least 4 at all times)** must be commanded to predefined, collision-clear **parked poses** positioned safely outside the active assembly volume and outside critical overhead/angled camera sightlines.
- **Explicit Exclusion from Planning, Deadlock & Occlusion:** Because inactive arms are verifiably parked outside the active table envelope, they are **excluded from active multi-arm motion planning, deadlock resolution, and physical self-occlusion checks**—represented to the planner solely as static, out-of-envelope parked collision geometry.

Address:
- Virtual-workspace geometry (e.g., quadrant/sector partitioning, vertical corridor reservations, and dynamic zone sizing vs. fixed virtual cells), including **dynamic active-arm scaling** (fewer active arms for PB&J), **paired adjacent virtual zones** for bimanual wrap rolling, and **asynchronous hot-press zone load/unload** while other arms assemble subsequent orders during grill dwell cycles.
- Atomic **park-verify-unlock-activate** handoff protocols ensuring a departing arm reaches and locks its parked state *before* an incoming arm claims the overlapping virtual zone—implemented as a deterministic **`ctrlX CORE` PLC zone-lock gate** mirrored with ROS 2 over the **`ctrlX Data Layer`** and backed by **`ctrlX SAFETY` SafeMotion / encoder parked-pose verification**.
- How capping active concurrency at ≤4 arms bounds composite planning DoFs (~24–28 DoFs, further factored by disjoint virtual zones) and eliminates 8-arm deadlock while preserving the compact footprint and hardware redundancy of an 8-arm single table.
- **All five mandatory cross-cutting deep dives** specified below.

---

#### Section 4: Architecture 3 — Compact 3-Arm Shared-Workspace with Automatic Tool Changers (4 End-Effectors per Arm)

Design a minimalist, high-density cell reducing the hardware footprint to **3 robotic arms sharing a single workspace**, where **each arm is equipped with an Automatic Tool Changer (ATC) and 4 distinct, quick-swap end-effectors** (12 specialized tool roles available across the cell).

Address:
- Concrete allocation of the **3 × 4 = 12 end-effectors** across the **PB&J → deli → wraps → grilled** progression (Phase 1 PB&J bread vacuum, dedicated peanut-isolated PB spreader, jelly spreader, cutter/QA; plus deli protein/cheese/produce grippers, wrap-folding paddles, and heat-rated grill/press spatulas), including intentional cross-arm tool overlap for redundancy and allergen separation.
- Physical tool-rack layout (docking nests, drip trays, integrated tip-wipe/rinse stations, peanut-allergen segregation boundaries, and heat-shielded hot-tool docks) placed so tool swaps do not collide with the sandwich build zone or occlude cameras.
- Mechanical/pneumatic/electromagnetic ATC coupling, pneumatic/electrical pass-throughs, and latch/tool-ID verification sensors—with **`ctrlX CORE` PLC** controlling EtherCAT ATC pneumatic valves, tool-ID/seat sensors, wipe/rinse actuators, and press timers via **`ctrlX Data Layer`**, interlocked by **`ctrlX SAFETY`** against mid-motion unlatching or tool drops.
- Quantitative framing of **tool-swap latency overhead** vs. dramatic reductions in robot arm CapEx, floor footprint, and multi-arm collision complexity (3 active arms).
- **All five mandatory cross-cutting deep dives** specified below.

---

#### Section 5: Cross-Architecture Comparative Analysis & Recommendation

Provide a structured side-by-side **decision matrix** comparing **Architecture 1 (Linear Conveyor)**, **Architecture 2 (Single-Table Virtual Workspace, 8→4 Active)**, and **Architecture 3 (3 Arms × 4 ATC Tools)** across:

- Peak throughput (sandwiches/hour) & cycle-time variance
- Physical floor footprint & utility hookups
- Hardware CapEx, end-effector cost & maintenance complexity
- Inverse kinematics & multi-arm motion-planning compute load
- Primary overhead source (conveyor indexing vs. park/handoff latency vs. ATC tool-swap latency)
- Fault tolerance, degraded-mode operation & single-point-of-failure risk
- **Multi-format menu scaling (PB&J → deli / wraps / grilled)** & **asynchronous thermal dwell-time handling**
- High-mix customization flexibility & peanut-allergen changeover effort
- Sanitation / food-safety compliance & washdown accessibility
- Ideal commercial deployment profile (e.g., high-volume central commissary vs. compact dark kitchen vs. boutique/in-store kiosk)

Conclude with a clear architectural recommendation mapped to specific business constraints (volume, menu mix, real estate, customization level, and capital budget), plus a phased prototyping/validation roadmap starting with **Phase 1: PB&J MVP (simulation → bench) → Phase 2: Deli & Wraps → Phase 3: Grilled / Thermal Integration & Full Pilot Cell**.

---

### Mandatory Cross-Cutting Technical Deep Dives (Required for EACH of the 3 Architectures)

For **each** of Sections 2, 3, and 4, provide dedicated, architecture-specific subsections covering **all five** of the following pillars:

#### 1. ROS 2, `ctrlX CORE` & Software Architecture
- Describe the node/container graph across the companion **ROS 2 edge/GPU IPC** and **`ctrlX CORE`** (`ctrlX OS` / `ctrlX PLC` Snap apps), key topics, services, actions, and DDS QoS policies (e.g., `BEST_EFFORT` for streaming camera feeds, `RELIABLE` + `TRANSIENT_LOCAL` for state/zone locks and tool IDs, real-time executor isolation).
- Specify the **`ctrlX Data Layer` node/topic schema, EtherCAT fieldbus I/O mapping, deterministic PLC task-cycle timing, and bridge latency budget** connecting ROS 2 to `ctrlX CORE` peripherals (conveyor drives, press/grill PID & dwell timers, ATC valves/sensors, zone-lock gates).
- Specify the **TF2 frame tree** tailored to that architecture (e.g., moving conveyor/belt-tracking frames in Arch 1; dynamic virtual-workspace frames and parked-arm state frames in Arch 2; dynamically swapped tool-flange and TCP frames in Arch 3).
- Show how MoveIt 2 planning scenes, `ros2_control` controller managers, and `ctrlX PLC` cyclic tasks remain synchronized without blocking deterministic servo or PLC loops.

#### 2. Gemini Robotics ER 2 — Outcome Reasoning & Dynamic Adaptation
Highlight how Gemini Robotics ER 2 reasons through **competing possible outcomes**, monitors execution continuously via its **think-and-act** loop, and **adapts dynamically** rather than executing brittle hardcoded scripts:
- Detail the sensory inputs (multi-view RGB-D/video, force/torque telemetry, task state summaries), structured outputs (grounded 3D target poses, grasp/placement rankings, risk assessments, ROS 2 tool calls), and latency-management strategy (overlapping background ER 2 reasoning with ongoing robot motion).
- Explain **counterfactual outcome reasoning** (e.g., evaluating whether spreading thick PB on fragile bread will tear the crumb, predicting whether a wet tomato on tilted bread causes slippage or a tortilla fold will tear/unravel, assessing grill over-browning vs. assembly queuing during dwell time, preventing visual occlusion from arms or steam, or deciding whether a tool swap is worth the time penalty versus reassigning an adjacent arm).
- Walk through **at least three concrete recovery/adaptation scenarios specific to that architecture**:
  1. *Deformable / irregular food variance* (e.g., PB&J bread tearing or uneven jelly coverage, curled lettuce, torn meat slice, tortilla fold slip/tear, or uneven grill sear/melt).
  2. *Execution / hardware fault recovery* (e.g., Arch 1: dropped ingredient or jammed conveyor index; Arch 2: failed park confirmation or blocked virtual-zone handoff; Arch 3: dropped tool, missed ATC latch, or residual PB/jelly/sauce contamination).
  3. *Dynamic order & capacity adaptation* (e.g., strict peanut-allergen exclusion, grill dwell-time conflict/over-browning recovery, depleted ingredient bin, or a faulted arm triggering real-time task reallocation across remaining stations, virtual workspaces, or tool-equipped arms).

#### 3. Safety Architecture
- **Enforce the non-negotiable rule:** Neither **Gemini Robotics ER 2** nor non-safe **ROS 2** or standard **`ctrlX CORE` PLC** logic has safety-critical authority—none of them can override, bypass, or silence certified safety interlocks.
- Detail standards-aligned functional safety engineering (**ISO 10218-1/-2**, **ISO/TS 15066**, **ISO 13849-1 PLd/PLe**) centered on **`ctrlX SAFETY` (SAFEX-C over FSoE / SafeMotion)**: dual-channel E-stop, light curtains/area scanners, safety-rated monitored stop (SMS), speed and separation monitoring (SSM), and power/force limiting where applicable.
- Specify **architecture-specific deterministic interlocks**:
  - *Arch 1:* `ctrlX SAFETY` FSoE conveyor-stop interlocks, pinch-point guarding, hot-press guarding, and zone-isolated E-stop partitions.
  - *Arch 2:* Dual-layer (`ctrlX SAFETY` SafeMotion / hardware-encoder verification + `ctrlX CORE` PLC / ROS 2 zone mutex) virtual-zone mutual exclusion, verified **parked-pose safe positions** before activating any replacement arm, and guaranteed ≤4 active arm enforcement.
  - *Arch 3:* `ctrlX SAFETY` ATC mechanical latch-engagement, pneumatic pressure/seat-check interlocks, safe tool-drop prevention on E-stop, and blade/sharp-effector + hot-press guarding inside/outside the rack.
- Include **food-safety, allergen segregation & thermal interlocks**: washdown ratings, food-grade lubricants, strict **peanut/tree-nut allergen segregation** (dedicated tools/zones and changeover protocols when PB&J shares a cell with nut-free deli/wraps/grilled items), raw-vs-ready-to-eat separation, and **thermal/burn/fire interlocks** (hot-surface exclusion zones, panini-press pinch guarding, over-temp alarms, and safe retract/heater power-cutoff on E-stop).

#### 4. Orchestration & Concurrency Control
- Define the full **4-layer hierarchical orchestration stack**:
  `Gemini Robotics ER 2 (semantic planner & adaptive supervisor)` → `ROS 2 Task Executive / BehaviorTree.CPP, MoveIt 2 & ros2_control (Edge IPC)` ↔ `ctrlX CORE PLC & EtherCAT Master (via ctrlX Data Layer)` ← `ctrlX SAFETY (SAFEX-C / FSoE Hard Override)`.
- Explain task decomposition, dispatching, preemption/cancellation semantics, and architecture-specific **synchronization and deadlock-prevention mechanisms** (pipeline takt synchronization in Arch 1; atomic virtual-workspace lock acquisition and parked-arm state machines in Arch 2; shared-tool and shared-workspace reservation/scheduling plus batching to minimize swaps in Arch 3).
- Show how the task executive validates every ER 2 tool-call proposal against deterministic preconditions across **both ROS 2 and `ctrlX CORE` PLC states** before execution.

#### 5. Inverse Kinematics (IK) & Motion Planning
- Specify the IK formulation and solver strategy (e.g., analytical **IKFast**, numerical **TRAC-IK** / **BioIK** / **PickNik IK**, constrained/GPU-accelerated solvers where warranted), redundancy resolution (if 7-DoF arms are used), singularity/joint-limit avoidance, **force/impedance-compliant trajectories** (for viscous PB&J spreading and deformable tortilla folding), and trajectory planners (**MoveIt 2** with Pilz Industrial Motion Planner for deterministic Cartesian/PTP segments and OMPL/STOMP/CHOMP for collision-aware transitions).
- Address **architecture-specific IK and planning scene requirements**:
  - *Arch 1:* Moving-frame / encoder-synchronized conveyor-tracking IK (if continuous) vs. indexed static-frame IK (if stop-and-index), with strict velocity/acceleration bounds.
  - *Arch 2:* Dynamic planning-scene masking that enforces **virtual workspace bounding volumes** and treats the **≥4 parked arms as static external geometry** excluded from active C-space planning—showing the exact reduction in planning dimensionality and solve time, plus coordinated paired-zone planning for bimanual wraps.
  - *Arch 3:* Runtime kinematic-chain, **TCP (Tool Center Point) transform**, collision-geometry, and **payload/inertia tensor reconfiguration** in both MoveIt 2 and `ros2_control` dynamics/gravity-compensation models immediately following every ATC swap (e.g., lightweight compliant spreader vs. wrap paddle vs. heat-rated grill spatula).

---

### Formatting, Diagrams & Quality Standards

- Use clean Markdown with numbered headings, concise engineering tables, and concrete specifications (units, latency budgets, DoF counts, QoS settings, safety levels, example ROS 2 interfaces/action names, and pseudocode/schemas where helpful).
- Include **Mermaid diagrams** throughout the document:
  - A diagram illustrating naive 8-arm failure modes (overlap, occlusion, deadlock).
  - Top-down physical/virtual **cell layout diagrams** for each of the 3 architectures.
  - At least one **4-layer system architecture diagram** showing **Gemini Robotics ER 2**, **ROS 2 (Edge/GPU IPC)**, **`ctrlX CORE` PLC (`ctrlX Data Layer` / EtherCAT)**, and **`ctrlX SAFETY` (SAFEX-C / FSoE)**—highlighting both deterministic vs. probabilistic and safe vs. non-safe boundaries.
  - **Sequence or state diagrams** for key orchestration flows: conveyor indexing/recovery (Arch 1), atomic virtual-zone handoff & park verification (Arch 2), and ATC tool swap + dynamic IK/TCP reload (Arch 3).
- Clearly label illustrative engineering estimates (e.g., cycle times, swap durations, latency budgets, safety stop distances) as assumptions rather than vendor-guaranteed figures.
- Avoid marketing language or vague claims; every claim about Gemini Robotics ER 2 or ROS 2 must translate into a concrete software interface, control invariant, or failure-recovery behavior.
