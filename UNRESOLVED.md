# Unresolved Engineering Gaps & Expert Review Backlog

## Purpose

This document tracks open technical gaps, industrial-robotics critiques, and graduate-study rigor items identified during a critical review of [`README.md`](./README.md), [`ARCHITECTURE_BRIEF.md`](./ARCHITECTURE_BRIEF.md), [`PROMPT.md`](./PROMPT.md), and [`ALTERNATIVES.md`](./ALTERNATIVES.md) from the perspective of a **Principal Industrial Robotics Engineer / Robotics PhD Committee**.

Each item remains **open** until backed by quantitative modeling, concrete hardware/safety specifications, or simulation/bench validation.

---

## Validated Strengths (Baseline to Preserve)

Future revisions should preserve these core architectural decisions:

- **4-Layer Control & Safety Boundary:** Cleanly separating probabilistic embodied AI (`Gemini Robotics ER 2`), robotics orchestration & IK (`ROS 2` on Edge/GPU IPC), deterministic industrial cell automation (`ctrlX CORE` PLC / EtherCAT bridged via `ctrlX Data Layer`), and certified functional safety (`ctrlX SAFETY` SAFEX-C / FSoE)—with zero safety authority granted to ER 2 or non-safe ROS 2/PLC logic.
- **Honest Surrogate Framing:** Explicitly framing **PB&J → Deli → Wraps → Grilled** as a complexity ladder for multi-arm engineering trade-offs rather than prescribing a literal 8-arm kitchen appliance.
- **Structural Multi-Arm Decoupling:** Avoiding naive coupled 8-arm shared-workspace planning through three distinct paradigms—physical station decoupling (Arch 1), bounded concurrency with parked arms (Arch 2), and tool consolidation (Arch 3).

---

## Open Engineering & Industrial Gaps

### 1. Quantitative Engineering Math (Takt, Geometry, Latency & Yield)

Current comparisons in [`ARCHITECTURE_BRIEF.md`](./ARCHITECTURE_BRIEF.md) are primarily qualitative (`>150+ items/hr`, "Medium–High").

- [ ] **Stage-by-stage cycle-time & Gantt budgets:** Quantify realistic durations for every stage and overhead source across all four menu tiers—e.g., thick PB spreading (~6–10 s), deli layering, bimanual wrap fold-tuck-roll, panini/grill dwell (~90–180 s), and ATC tool swap + tip wipe + TCP reload (~5–12 s). Show whether Arch 3 spends an excessive fraction of cycle time swapping/wiping tools, and how many parallel press lanes Arch 1 requires to avoid starving/blocking the line.
- [ ] **Compounded first-pass yield & scrap math:** Model how per-stage reliability compounds across 8 stages (for example, $0.98^8 \approx 85.1\%$ first-pass yield, which produces unacceptable food waste). Establish target per-stage reliability, automated recovery success rates, and acceptable scrap ceilings.
- [ ] **End-to-end latency budget:** Break down deterministic and probabilistic latency from RGB-D capture → `Gemini Robotics ER 2` inference → `MoveIt 2` IK/motion solve → `ctrlX Data Layer` bridge → EtherCAT fieldbus cycle → robot drive response.

### 2. OEM Robot Controllers, Servo Interfaces & Control-Cabinet Footprint

The 4-layer diagram in [`ARCHITECTURE_BRIEF.md`](./ARCHITECTURE_BRIEF.md) currently shows `ROS 2 (ros2_control)` connecting directly to `Robotic Arms` without accounting for industrial vendor hardware.

- [ ] **Explicit OEM robot controller layer:** Specify where industrial arm controllers (e.g., Fanuc, ABB, Stäubli, UR) sit in the wiring and real-time topology. Most industrial arms do not permit a Linux IPC to close 1 kHz servo loops directly without a vendor real-time streaming interface (or native EtherCAT drives driven by `ctrlX MOTION`).
- [ ] **Clock synchronization & servo interface contract:** Define how `ros2_control`, OEM controllers/drives, `ctrlX CORE` EtherCAT, and `ctrlX SAFETY` FSoE synchronize clocks and handle packet loss or jitter.
- [ ] **Cabinet footprint, power & thermal rejection:** Account for **8 controller cabinets + PLC/safety enclosure** (Arch 1 & Arch 2) vs. **3 controller cabinets** (Arch 3). Because cabinets often consume as much floor area and cooling as the robot table itself, revise the "compact footprint" comparisons accordingly.

### 3. Architecture 2 Physical Packing, CapEx Paradox & SafeMotion Limits

- [ ] **Scaled 2D/3D reach-envelope layout:** Prove geometrically that **8 6-DoF arms** can mount around one compact table alongside chilled ingredient hoppers within reach, a hot press/griddle, cable/air dress packs, and space for **≥4 parked arms outside both the active work envelope AND all overhead/angled camera frustums**. Evaluate overhead/inverted gantry mounting vs. table-edge mounting.
- [ ] **Hardware utilization & CapEx justification:** Purchasing 8 arms, 8 OEM controllers, and 8 SafeMotion licenses while architecturally forcing **≥50% of robot hardware to sit idle at all times** requires explicit ROI justification (uptime, changeover speed, elimination of ATC wear) compared to Arch 1 and Arch 3.
- [ ] **Static vs. dynamic `ctrlX SAFETY` SafeMotion zones:** Clarify that certified SafeMotion / Safe Limited Position (SLP) enforces **discrete, pre-certified static envelopes** switched via certified FSoE signals—*not* arbitrary continuously morphing 3D boxes emitted by `MoveIt 2`. Explicitly separate **pre-certified static safety envelopes** from **dynamic `MoveIt 2` collision-planning volumes**.

### 4. Food-Grade Sanitation (IP69K), Allergen Reality & Thermal Co-Location

Under FDA / USDA / EHEDG / NSF food-safety standards, hygiene often dictates mechanical topology before kinematics does.

- [ ] **IP69K washdown feasibility for ATCs (Arch 3):** Pneumatic ports, electrical contacts, and locking balls inside Automatic Tool Changers trap peanut butter, jelly, grease, and microbes. Specify how a 12-tool food-grade ATC survives daily **IP69K caustic washdown**, or evaluate hygienic sealed alternatives/disposable contact sleeves.
- [ ] **True peanut-allergen cross-contamination isolation:** Dedicated PB spreaders (Arch 3) or dedicated virtual zones (Arch 2) do not prevent cross-contact if nut-free deli sandwiches or wraps later touch the **same conveyor belt, table fixture, or panini press platen**, or share airborne crumb/drip paths. Define whether certification requires disposable liners/carriers, dedicated press platens, physical splash partitions, or physically separate lines.
- [ ] **Hot press + chilled food + optics co-location:** Address locating a ~200 °C press/griddle near chilled lettuce, dairy, and meats (food-safety danger zone 4–60 °C) and RGB-D cameras. Specify thermal barriers, forced exhaust/grease shielding, anti-condensation optics protection, and camera drift/fouling mitigation.

### 5. Contact-Rich Manipulation & Passive Fixturing Scope Boundaries

- [ ] **Hybrid force/position (admittance/impedance) control spec:** Spreading viscous PB on fragile bread without tearing the crumb and tucking/rolling a deformable tortilla are contact-rich control problems, not pure IK problems. Specify **6-axis wrist F/T sensors**, high-rate force-control loops (≥250–1000 Hz), compliant end-effector mechanics, and contact-transition stability criteria.
- [ ] **Passive fixturing vs. active dexterity boundaries:** Apply the industrial-engineering principle of *not solving with a 6-DoF robot + VLM what a \$200 passive jig solves deterministically*. Explicitly define which functions stay in scope for active robotics vs. deterministic automation (e.g., bread alignment nests, tortilla folding cradles, metered pump/extrusion nozzles rather than dipping a knife into a jar).

### 6. VLM Failure Modes, Network Outages & Fallback Determinism (FMEA / HAZOP)

- [ ] **Deterministic degraded mode on AI failure/outage:** Specify exact behavior if `Gemini Robotics ER 2` times out, loses cloud connectivity mid-order, or outputs an invalid/hallucinated 3D keypoint—including safe hold states, deterministic BehaviorTree fallback paths, and operator escalation/purge procedures.
- [ ] **Retry-livelock prevention:** Enforce hard retry counters, watchdog timeouts, and state-transition bounds so VLM-driven error recovery cannot loop indefinitely (e.g., repeated tip-wipe / re-grasp / re-spread livelocks).
- [ ] **Formal FMEA / HAZOP table:** Document failure modes, detection methods, severity/likelihood ratings, and deterministic mitigations across all four stack layers and all four menu phases.

### 7. Graduate-Study Academic Rigor

If RoboPBJ is developed into an MS/PhD-level thesis, capstone, or publication, add:

- [ ] **Formal optimization problem formulation:** Define explicit decision variables, hard constraints (precedence, zone capacity, allergen isolation, thermal dwell, safety envelopes), and objective functions (throughput, \$/unit, total floor footprint in m² including cabinets, OEE, changeover time, scrap rate).
- [ ] **Formal deadlock-freedom proof (Arch 2):** Model the `park → verify → unlock → activate` handoff protocol as a formal state machine / Petri net (or temporal-logic spec) and prove deadlock-freedom and mutual exclusion under ≤4 active arms.
- [ ] **Related work & citations:** Ground the study in Multi-Robot Motion Planning (MRMP), food-grade robotics (e.g., Stäubli HE, ABB FlexPicker), compliant/deformable manipulation, industrial `ctrlX` / FSoE architectures, and VLA/embodied-reasoning benchmarks.
- [ ] **Falsifiable experimental & ablation plan:** Specify concrete hypotheses, synthetic fault-injection tests in Isaac Sim / MuJoCo / Gazebo, and quantitative ablation metrics (e.g., `MoveIt 2` OMPL vs. `cuRobo` solve-time distributions; `Gemini Robotics ER 2` vs. deterministic BehaviorTree recovery success rates).

---

## Priority Resolution Roadmap

Top 5 additions that most raise the engineering and academic rigor of the study:

- [ ] **1. Quantitative Takt, Cycle-Time & Throughput Model** — Realistic assumed timings for PB&J, deli, wraps, grill dwell, tool-swap/wipe overhead, and compounded yield math to back up the comparison matrix.
- [ ] **2. Scaled Cell Layout & Kinematic Envelope Spec** — Robot class, reach envelopes, cabinet/enclosure footprint, overhead vs. table mounts, camera frustums, and hot vs. chilled zone separation.
- [ ] **3. Hardware Interface & Static Safety Zone Spec** — Explicit wiring/clock-sync diagram connecting `ros2_control`, OEM robot controllers/drives, `ctrlX CORE` EtherCAT, and pre-certified static `ctrlX SAFETY` SafeMotion envelopes.
- [ ] **4. Contact-Control, Hygiene & Allergen Appendix** — 6-axis F/T admittance control for spreading/wrapping, IP69K washdown constraints on ATCs, disposable liners/platen segregation for peanut isolation, and passive-fixture boundaries.
- [ ] **5. FMEA & Formal Verification Section** — Formal deadlock-freedom state machine for Arch 2, ER 2 timeout/hallucination fallback behavior, retry bounds, and measurable simulation validation criteria.
