# RoboPBJ — Multi-Arm Sandwich Assembly Architecture Brief

**Audience:** Business Analysts, Operations & Product Stakeholders  
**Scope:** Evaluating 3 viable robotic architectures for a progressive food-assembly workflow—starting with **PB&J** (Phase 1 MVP) and scaling to **deli sandwiches, wraps, and grilled items**—using **ROS 2**, **`ctrlX CORE` (PLC)**, **`ctrlX SAFETY`**, and **Gemini Robotics ER 2**

---

## Executive Summary

Automating food assembly is challenging because ingredients are soft, sticky, irregular, and variable across orders. **RoboPBJ** starts with **Peanut Butter & Jelly (PB&J)** as the Phase 1 baseline surrogate and generalizes the same **unified 8-stage pipeline** to cover **cold deli sandwiches, wraps, and grilled items (paninis/melts)**:

1. **Base substrate** — Bread, roll, or flat tortilla
2. **Viscous spreads & condiments** — PB & jelly (Phase 1); deli sauces, mustard/mayo, or exterior butter/oil
3. **Protein** — Sliced meats or plant proteins *(skipped for PB&J)*
4. **Cheese** — Pliable, tacky slices *(skipped for PB&J)*
5. **Fresh / wet produce** — Curled lettuce, wet tomato, loose toppings *(skipped for PB&J)*
6. **Closing / shaping** — Top bread cap, or **bimanual fold-tuck-roll** for wraps
7. **Thermal finishing & cutting** — Optional hot press/griddle dwell (for grilled items), plus press/bisect
8. **Visual QA & packaging handoff** — Spread coverage, stack/fold integrity, melt/sear quality, and allergen compliance

All three architectural options share a **four-layer control stack** that separates adaptive AI reasoning, robotics motion planning, deterministic industrial PLC/EtherCAT automation, and certified functional safety:

```mermaid
flowchart TB
    ER2["Gemini Robotics ER 2 (Adaptive Brain)<br/>Continuous think-and-act video reasoning, outcome checks & dynamic task plans"]
    ROS["ROS 2 on Edge/GPU IPC (Robotics Orchestration & IK)<br/>BehaviorTree task checks, TF2 frames, MoveIt 2 IK & ros2_control arm motion"]
    CTRLX["ctrlX CORE PLC & Data Layer (Deterministic Cell Control)<br/>IEC 61131-3 PLC, EtherCAT I/O, conveyor/press/ATC control & zone gating"]
    SAFETY["ctrlX SAFETY / SAFEX-C (Non-Negotiable Guardrail)<br/>ISO 10218 / ISO 13849-1 FSoE E-stops, SafeMotion, zones & thermal interlocks"]
    CELL["Robotic Arms, End-Effectors, Press/Grill & Assembly Line"]

    ER2 -- "Advisory tool calls & targets" --> ROS
    ROS <-- "ctrlX Data Layer (real-time state & gates)" --> CTRLX
    ROS -- "Validated arm trajectories" --> CELL
    CTRLX -- "EtherCAT conveyor, press, ATC & I/O" --> CELL
    CELL -- "Cameras & force telemetry" --> ER2
    CELL -- "Joint states & sensors" --> ROS
    SAFETY -. "Hardwired / FSoE stop (ER 2 & non-safe PLC have zero authority)" .-> CELL
    SAFETY -. "Certified safety status (FSoE)" .-> CTRLX
```

- **Gemini Robotics ER 2 (Adaptive Brain):** Continuously watches cameras while robots move ("think-and-act"), weighs possible outcomes (bread tearing, spread slippage, wrap unraveling, over-browning, jams, bottlenecks), and dynamically adapts plans.
- **ROS 2 on Edge/GPU IPC (Robotics Orchestration & IK):** Validates every AI proposal before execution, tracks 3D coordinate frames (`TF2`), calculates arm joint angles (**Inverse Kinematics / IK**), and drives smooth, compliant arm motion (`MoveIt 2` + `ros2_control`).
- **`ctrlX CORE` PLC & Data Layer (Deterministic Cell Control):** Runs `ctrlX OS` / IEC 61131-3 PLC logic as the **EtherCAT master** for deterministic cell peripherals (conveyor indexing, hot press/grill PID & dwell timers, ATC pneumatic valves, I/O, and zone-lock gating), exchanging real-time state with ROS 2 over the **`ctrlX Data Layer`**.
- **`ctrlX SAFETY` / SAFEX-C (Non-Negotiable Guardrail):** Enforces certified industrial, SafeMotion, and thermal interlocks over **FSoE** independently of software, standard PLC code, or AI. **Neither Gemini Robotics ER 2 nor non-safe ROS 2 / PLC logic has safety-critical authority.**

> **Key Takeaway:** Putting 8 arms around one table in the standard way fails mathematically and operationally. Choose **Architecture 1** for peak standardized PB&J/deli volume, **Architecture 2** for compact redundancy and high-mix agility across PB&J, deli, wraps, and grilled items, or **Architecture 3** for lowest capital cost and tightest multi-format retail footprint.

---

## 1. Why Naive 8-Arm Shared-Workspace Control Fails

While a PB&J alone uses only a subset of stages, running 8 standard robotic arms simultaneously in one open workspace to handle PB&J, deli, wraps, and hot grill stations together breaks down under real-world speed and reliability requirements:

- **Planning Explosion (Missed Throughput):** Coordinating 8 arms together creates ~48–56+ coupled joints. Computing collision-free paths—including coordinated wrap folds—in real time causes severe, unpredictable delays.
- **Deadlock & Congestion:** Overlapping reach envelopes force arms to repeatedly yield, oscillate, or block each other above the central assembly area—stalling production.
- **Physical & Visual Self-Occlusion:** Arms physically block neighboring arms' approach paths (*physical occlusion*) and block overhead cameras (*visual occlusion*), compounded by steam and heat shimmer from grilled/panini stations that degrade Gemini Robotics ER 2 visibility.
- **Safety, Allergen & Thermal Risk:** Tightly packed moving hardware complicates emergency stopping boundaries, increases collision zones, magnifies **severe peanut-allergen cross-contamination risk** between PB&J and non-nut items, and introduces hot-surface/burn hazards.

---

## 2. Architecture 1 — Classic Linear Indexing Conveyor (8 Arms)

Eight dedicated arms sit side by side along a **stop-and-index conveyor belt**, each owning one fixed assembly station with physically separated work zones.

- **Menu Scaling (PB&J → Deli / Wraps / Grilled):** Excels on standardized **PB&J** (unused protein/cheese/produce stations stay idle or bypassed) and high-volume **deli** runs. However, **wraps** require coordinated folding at a single station, and multi-minute **press/grill dwell times** break rigid stop-and-index takt times unless off-belt buffering or parallel press lanes are added.
- **ROS 2, `ctrlX CORE` & Orchestration:** `ctrlX CORE` PLC owns EtherCAT stop-and-index conveyor control, presence sensors, and hot-press dwell timers via the **`ctrlX Data Layer`**; ROS 2 coordinates station frames and task trees as a sequential pipeline synchronized to index ticks, skipping bypassed stages per recipe.
- **Inverse Kinematics (IK):** Uses fast, static-frame IK while the belt pauses at each index—far simpler and more reliable than tracking a continuously moving belt.
- **Safety:** **`ctrlX SAFETY` (SAFEX-C / FSoE)** enforces zone-isolated E-stops, conveyor pinch-point guarding, belt-stopped interlocks before any arm descends, and thermal/press guarding at grilled stations—paired with strict peanut-allergen lane discipline.
- **Gemini Robotics ER 2 (Outcome Reasoning & Adaptation):** Checks PB&J spread coverage for tearing or edge overflow, adjusts grasps for curled lettuce/tilted bread or slipped wrap edges, catches dropped items/belt jams before cascading down the line, skips allergen steps dynamically, and flags uneven searing or defective items to a reject lane.
- **Business Profile:** Highest throughput and proven industrial reliability for standardized lines, but requires the **largest floor footprint**, struggles with asynchronous grill dwell times without extra buffering, and slows down if a single station stalls.

---

## 3. Architecture 2 — Single-Table Virtual-Workspace (8 Arms, Max 4 Active)

All 8 arms mount around **one compact table** and operate strictly inside **virtually assigned workspace zones**. A hard architectural invariant caps concurrency at **at most 4 active arms**; the remaining **≥4 inactive arms** stay in fixed **parked poses** outside the active zone and camera sightlines, excluded from motion planning, deadlock checks, and self-occlusion.

- **Menu Scaling (PB&J → Deli / Wraps / Grilled):** Adapts naturally across all four formats—**PB&J** wakes only the required arms while unused arms stay parked; **deli** rotates across all 8 arms (≤4 active); **wraps** reserve paired adjacent virtual zones for bimanual fold-tuck-roll; **grilled items** let one arm load/unload a hot press zone while other arms asynchronously assemble subsequent orders during grill dwell time.
- **ROS 2, `ctrlX CORE` & Orchestration:** A centralized ROS 2 zone-lock arbiter coordinates with **`ctrlX CORE` PLC** deterministic zone gating over the **`ctrlX Data Layer`** to enforce atomic **park → verify → unlock → activate** handoffs so an incoming arm can never claim a zone until the departing arm is confirmed parked.
- **Inverse Kinematics (IK):** MoveIt 2 dynamically masks parked arms as static external obstacles, bounding live planning to **≤4 arms (~24–28 DoFs)** split across non-overlapping virtual zones—eliminating 8-arm deadlock while supporting paired-zone bimanual wraps.
- **Safety:** Dual-layer enforcement (**`ctrlX SAFETY` SafeMotion / FSoE** hardware/encoder safe-position confirmation + **`ctrlX CORE` PLC** / ROS 2 zone mutex) guarantees parked status before activating replacements, strictly caps active arms at 4, enforces thermal-zone safe-position interlocks near hot presses, and isolates peanut-allergen zones.
- **Gemini Robotics ER 2 (Outcome Reasoning & Adaptation):** Evaluates competing handoff orders and grill dwell timing to prevent occlusion or queuing, adjusts spread/fold trajectories when bread tears or tortillas wrinkle, recovers from failed park checks or dropped food, and dynamically reassigns virtual zones if an arm faults or a bin empties.
- **Business Profile:** **Compact footprint with built-in 8-arm redundancy** and high multi-format flexibility across PB&J, deli, wraps, and grilled items; trades slightly lower peak speed (park/handoff pauses) for higher software orchestration complexity.

---

## 4. Architecture 3 — Compact 3-Arm Cell with Automatic Tool Changers

Hardware shrinks to **3 arms sharing a single table**, where each arm carries an **Automatic Tool Changer (ATC)** and accesses **4 specialized end-effectors** (12 total tools across the progression). Phase 1 **PB&J** uses a core, nut-segregated subset (bread vacuum, dedicated PB spreader, jelly spreader, cutter/QA), while Phases 2–4 add **deli** grippers (protein/cheese/produce), **wrap-folding** paddles, and heat-rated **grill/press** spatulas on the same rack—with intentional cross-arm overlap for redundancy and allergen separation.

- **ROS 2, `ctrlX CORE` & Orchestration:** ROS 2 coordinates just 3 arms, batches assembly steps to minimize tool swaps, and updates tool coordinate frames (`TF2`) automatically on each swap, while **`ctrlX CORE` PLC** drives EtherCAT ATC pneumatic valves, tool-ID/seat sensors, wipe stations, and press timers via the **`ctrlX Data Layer`**.
- **Inverse Kinematics (IK):** Lowest multi-arm planning load, paired with automatic runtime reload of the kinematic chain, **Tool Center Point (TCP)** offset, collision shape, and payload/inertia properties after every tool change (e.g., compliant spreader vs. heavy heat-rated spatula).
- **Safety:** **`ctrlX SAFETY` (SAFEX-C / FSoE)** verifies pneumatic/mechanical ATC latch sensors before motion, prevents tool drops during E-stops, guards sharp blades and hot tools/presses in and out of the rack, and enforces physical segregation of **peanut-allergen tools** from nut-free tools.
- **Gemini Robotics ER 2 (Outcome Reasoning & Adaptation):** Weighs tool-swap latency and active grill dwell times against delegating a step to another arm already holding a compatible tool, detects missed latches, messy PB/jelly spreaders, or torn wraps (triggering wipe/re-dock or correction), and rebalances work across the remaining 2 arms if one fails.
- **Business Profile:** **Lowest robot CapEx and smallest footprint** with high multi-format versatility; peak throughput is bounded by ATC tool-swap overhead and hot-press turn times.

---

## 5. Comparison & Business Recommendation

### Topology Snapshot

```mermaid
flowchart LR
    subgraph A1["Arch 1: Linear Conveyor (8 Arms)"]
        direction LR
        S1["Stn 1..4"] --> S2["Belt Index"] --> S3["Stn 5..8"]
    end
    subgraph A2["Arch 2: Single Table (8 Arms, <=4 Active)"]
        direction TB
        ACT["Active <=4 Virtual Zones"] --- PRK["Parked >=4 (Outside View & Plan)"]
    end
    subgraph A3["Arch 3: Compact Cell (3 Arms x 4 Tools)"]
        direction TB
        T3["3 Shared Arms"] --- RACK["12 ATC End-Effectors on Rack"]
    end
```

### Business Decision Matrix

*Note: Ratings are qualitative planning estimates; exact throughput, footprint, and cost require pilot validation.*

| Dimension | Arch 1: Linear Conveyor (8 Arms) | Arch 2: Single-Table Virtual Workspace (8→4 Active) | Arch 3: 3-Arm ATC Cell (3×4 Tools) |
| :--- | :--- | :--- | :--- |
| **Peak Throughput** | Highest (parallel pipeline) | Medium–High (bounded by 4 active) | Lower–Medium (limited by 3 arms + swaps) |
| **Floor Footprint** | Largest (long linear line) | Compact (single table) | Smallest (high-density cell) |
| **Hardware CapEx** | High (8 arms + conveyor) | High (8 arms, no conveyor) | Lowest (3 arms + 12 tools/ATC racks) |
| **Primary Overhead** | Conveyor stop-and-index ticks | Park-verify-handoff pauses | Tool-swap & wipe latency |
| **IK & Planning Load** | Low (8 independent static zones) | Medium (≤4 active masked zones) | Lowest (3 arms, runtime TCP swaps) |
| **Fault Tolerance** | Low–Medium (single station can block line) | High (inactive arms can take over) | Medium–High (2 arms cover via shared tools) |
| **PB&J → Deli / Wraps / Grilled Scaling** | Strong for PB&J/deli; rigid indexing stressed by wraps & grill dwell | Strong across all 4 (paired zones for wraps, async grill dwell) | Strongest multi-format modularity via ATC tool expansion |
| **Menu / Allergen Agility** | Low–Medium (fixed stations; lane segregation) | High (dynamic zone & peanut-allergen assignment) | Highest (dedicated nut-free/peanut & thermal ATC tools) |
| **Sanitation / Washdown** | Harder (long belt, mechanics & press grease) | Moderate (single table, 8 bases, thermal zone) | Easiest (compact cell, removable wipe/rinse tools) |
| **Best-Fit Deployment** | High-volume standardized PB&J/deli commissary | Compact dark kitchen / high-mix multi-format hub | In-store kiosk / boutique café (full menu) |

### Recommended Path Forward

- **High-volume, standardized PB&J or deli production (>150+ items/hr target):** Select **Architecture 1** for maximum deterministic throughput and straightforward maintenance.
- **Urban dark kitchens running high-mix PB&J, deli, wraps & grilled orders:** Select **Architecture 2** for compact footprint, asynchronous grill dwell handling, redundant capacity, and strong AI-driven flexibility without conveyor mechanics.
- **Capital- or space-constrained retail storefronts offering the full menu:** Select **Architecture 3** for lowest upfront investment, easiest cleaning, strict peanut-allergen tool separation, and modular expansion.

**Suggested Next Steps (Phased Validation):**
1. **Phase 1 — PB&J MVP (Digital Twin & Bench):** Model and test the **4-layer stack (`ER 2 → ROS 2 ↔ ctrlX Data Layer ↔ ctrlX CORE PLC ← ctrlX SAFETY`)**, force-compliant PB/jelly spreading, tip-wipe discipline, peanut-allergen isolation, and baseline cycle times on PB&J first (Gazebo/Isaac Sim → physical bench).
2. **Phase 2 — Deli & Wraps (High-Mix & Deformable Manipulation):** Expand to heterogeneous deli layers and bimanual wrap fold-tuck-roll, validating Gemini Robotics ER 2 occlusion handling and failure recovery.
3. **Phase 3 — Grilled / Thermal & Single-Cell Pilot:** Integrate hot press/griddle stations, **`ctrlX SAFETY` (FSoE)** thermal interlocks, and asynchronous dwell-time scheduling on `ctrlX CORE` before validating unit economics for fleet rollout.
