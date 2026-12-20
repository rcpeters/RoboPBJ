# RoboPBJ — Multi-Arm Robotics Architecture Study

## Why?

Honestly, this started as bar talk. Someone mentioned they couldn't find an industrial solution for an 8-arm robot—and couldn't spill *why* they needed one. So I invented a tasty reason.

## Purpose

In **RoboPBJ**, automated sandwich assembly is used as a **phased surrogate scenario**—starting with **Peanut Butter & Jelly (PB&J)** and generalizing to **deli sandwiches, wraps, and grilled items (paninis/melts)**—to model, analyze, and communicate the engineering trade-offs of **complex multi-arm robotic systems** built on **ROS 2**, **Bosch Rexroth `ctrlX CORE` (PLC) + `ctrlX SAFETY`**, and **Gemini Robotics ER 2**.

The goal is not literally to prescribe building an 8-arm sandwich machine—in commercial food production, dedicated fixed dispensers would typically handle simpler steps like bread placement or sauce dispensing. Instead, starting with the classic introductory CS **PB&J problem** and progressively scaling up exposes the core architectural challenges found in real-world multi-arm domains (e.g., industrial assembly, electronics manufacturing, lab automation, logistics kitting, and aerospace cells).

---

## Phased Menu Progression

RoboPBJ treats menu expansion as an engineering complexity ladder—each phase introduces a new class of manipulation, orchestration, or safety challenge:

| Phase | Format | New Robotics & Architecture Challenges |
| :--- | :--- | :--- |
| **Phase 1 (MVP)** | **PB&J** | Fragile bread, dual viscous spreads (thick PB + slippery jelly) requiring force-compliant spreading and tip-wipe discipline, strict **peanut-allergen isolation**, alignment, cutting, and visual QA |
| **Phase 2** | **Cold Deli Sandwiches** | Full multi-stage precedence (up to 8 stages) with heterogeneous soft, slippery, and irregular layers (sliced meats, tacky cheese, curled/wet produce) and stack-stability reasoning |
| **Phase 3** | **Wraps** | Deformable-sheet (tortilla) handling and **bimanual / coordinated fold-tuck-roll** manipulation without tearing, wrinkling, or self-occlusion |
| **Phase 4** | **Grilled / Paninis & Melts** | Exterior butter/oil prep, hot press/griddle load & unload, **asynchronous dwell-time scheduling** (breaking rigid linear takt times), steam/heat vision interference, and thermal safety interlocks |

---

## Why Sandwich Making Is a Useful Surrogate

| Sandwich Assembly Trait | General Multi-Arm Robotics Parallel |
| :--- | :--- |
| **Ordered, Optional & Asynchronous Stages** (PB&J subset → full deli layers → wrap rolling → timed grill dwell) | Multi-step pipelines with precedence constraints, optional station bypass, and asynchronous cycle-time balancing |
| **Diverse, Non-Rigid Materials** (fragile bread, viscous PB/jelly, slippery meat, curled lettuce, foldable tortillas) | Heterogeneous handling requiring specialized end-effectors, compliant force control, bimanual manipulation, and vision-guided grasping |
| **High-Mix Orders, Allergens & Thermal Zones** (strict peanut-allergen segregation, dietary exclusions, hot presses/griddles) | Rapid recipe/product changeovers, cleanroom/cross-contamination isolation, and hazardous-zone safety interlocks |
| **Shared-Workspace Contention** (coupled paths, bimanual wraps, camera blockage & grill steam) | Configuration-space (C-space) explosion, kinematic deadlock, physical/visual self-occlusion, safety-rated stopping, and dynamic replanning |

By framing these challenges around a universally understood task—beginning with PB&J—both technical architects and business stakeholders can cleanly compare strategies across **ROS 2 orchestration & inverse kinematics (IK), `ctrlX CORE` deterministic PLC / EtherCAT automation (bridged via `ctrlX Data Layer`), `ctrlX SAFETY` (FSoE) functional safety, and AI-driven adaptation (Gemini Robotics ER 2)**.

---

## Three Architectures Explored

All three designs avoid naive concurrent 8-arm shared-workspace control through distinct structural trade-offs, with different strengths as the menu scales from PB&J to deli, wraps, and grilled items:

1. **Linear Indexing Conveyor (8 Arms):** Physically separates stations along a stop-and-index belt for maximum pipelined throughput and simple static-frame planning. Handles standardized **PB&J** (unused stations bypassed) and **deli** runs best, but rigid indexing is stressed by bimanual **wraps** and asynchronous **grill** dwell times.
2. **Single-Table Virtual-Workspace (8 Arms, Max 4 Active):** Uses time-division zone locks so at most 4 arms operate at once; inactive arms stay parked outside the active zone and camera sightlines, excluded from planning, deadlock checks, and self-occlusion. Activates only needed arms for **PB&J** and scales smoothly to full **deli** rotation, paired-zone **wrap** rolling, and asynchronous **press/grill** dwell cycles.
3. **Compact 3-Arm Cell with Automatic Tool Changers (4 End-Effectors Each = 12 Tools):** Consolidates hardware to 3 shared arms that dynamically swap between 12 specialized tools, trading tool-swap overhead for lower CapEx, smaller footprint, and runtime IK/TCP reconfiguration. Starts with a nut-segregated **PB&J** tool subset and expands to **deli** grippers, **wrap**-folding paddles, and heat-rated **grill** spatulas on the same rack without adding arms.

---

## Repository Contents

- [`PROMPT.md`](./PROMPT.md) — Original and refined engineering prompt specifying the full architecture document requirements, PB&J-first phased progression, 4-layer stack (`ROS 2`, `ctrlX CORE` / `ctrlX Data Layer`, `ctrlX SAFETY`, `Gemini Robotics ER 2`), cross-cutting technical pillars, and diagram guidelines.
- [`ARCHITECTURE_BRIEF.md`](./ARCHITECTURE_BRIEF.md) — Concise, Business Analyst–oriented brief comparing the three architectures across PB&J, deli, wraps, and grilled items, the 4-layer control stack, key trade-offs, and phased deployment recommendations.
- [`ALTERNATIVES.md`](./ALTERNATIVES.md) — Practical alternatives, upgrades, and complementary tools across ROS 2, Gemini Robotics ER 2, `ctrlX CORE`, and `ctrlX SAFETY` mapped to each architecture and menu capability.
- [`UNRESOLVED.md`](./UNRESOLVED.md) — Open engineering gaps, industrial-robotics critiques, and graduate-study rigor items (takt/yield math, OEM controllers/cabinets, SafeMotion packing, IP69K/allergen isolation, force control, FMEA, and formal verification).
- [`INTEGRATORS.md`](./INTEGRATORS.md) — Solution vendors, system integrators, food-automation OEMs, hardware sub-vendors, and delivery models mapped to RoboPBJ's 4-layer stack and three architectures.
