# Solution Vendors & System Integrators for RoboPBJ

## Overview

No single vendor builds **all four layers** of **RoboPBJ** off the shelf—combining frontier embodied AI (**Gemini Robotics ER 2**), multi-arm **ROS 2 / MoveIt 2**, **Bosch Rexroth `ctrlX CORE` + `ctrlX SAFETY`**, and **IP69K washdown food mechanics** spans three distinct ecosystems.

Choosing the right partner depends on whether the goal is an **R&D architecture pilot** (validating the full stack described in [`ARCHITECTURE_BRIEF.md`](./ARCHITECTURE_BRIEF.md) and [`ALTERNATIVES.md`](./ALTERNATIVES.md)) or a **commercial food production line**.

---

## 1. ROS 2, MoveIt 2 & Embodied-AI Integrators *(Arch 2 & Arch 3 Software Stack)*

Best suited for owning the **edge/GPU IPC software stack**, multi-arm planning, force control, digital twins, and AI integration:

- **PickNik Robotics** — Primary maintainers of **MoveIt 2 / MoveIt Pro**; build custom multi-arm ROS 2 cells, `ros2_control` drivers, digital twins, and AI/vision manipulation pipelines. Strongest pure-play partner for the **ROS 2 + MoveIt 2 + Gemini Robotics ER 2** layer.
- **Southwest Research Institute (SwRI)** *(US, ROS-Industrial)* / **Fraunhofer IPA** *(EU)* — Applied R&D organizations experienced in bridging ROS 2, industrial PLCs, and certified functional safety for first-of-a-kind multi-arm prototypes.
- **Intrinsic** *(Alphabet)* — Software platform and integrator ecosystem built to connect industrial robot arms, PLCs/safety, and Google/DeepMind robotics AI—a natural commercial bridge where **Gemini Robotics ER 2** is central.
- **Realtime Robotics** *(component partner)* — Not a mechanical integrator, but specializes in conflict-free shared-workspace multi-arm collision avoidance (directly applicable to **Architecture 2**).

---

## 2. Industrial PLC (`ctrlX CORE`) & Tier-1 Turnkey Integrators *(Cell Hardware, Safety & Rollout)*

Best suited for owning **`ctrlX CORE` PLC / EtherCAT integration**, **`ctrlX SAFETY` (SAFEX-C / FSoE)** certification, mechanical builds, control cabinets, and multi-site scaling:

- **Bosch Rexroth Certified Solution Partners** *(via the `ctrlX` Partner Network)* — Regional industrial integrators certified specifically on **`ctrlX CORE`**, **`ctrlX Data Layer`**, **`ctrlX SAFETY` (SAFEX-C / FSoE)**, EtherCAT drives, and food-grade pneumatics.
- **JR Automation** / **ATS Automation** — Tier-1 turnkey factory integrators capable of full mechanical builds, control cabinets, UL / ISO 10218 safety validation, and multi-site fleet rollout. Typically overkill for a Phase 1 PB&J bench pilot, but right-sized for high-volume commercialization.

---

## 3. Food-Grade Sandwich & Wrap Automation Specialists *(Commercial Production — Arch 1)*

Best suited if the priority is shipping **commercial, washdown-certified food production lines** immediately rather than proving the full multi-arm ROS 2 research stack:

- **Grote Company** — Market leader in turnkey automated sandwich and wrap assembly lines (bread feeding, slicing, depositing, and vision-guided washdown robotic lidding/cutting using IP69K Stäubli arms).
- **JLS Automation** — Specializes in sanitary, IP69K washdown, vision-guided robotic food lines (including sandwich and protein assembly).
- **Chef Robotics** — AI/vision-enabled food-assembly robotics specifically engineered for high-mix ingredient placement onto bread, buns, and tortillas/wraps.

*Note:* Commercial food OEMs will typically replace simpler articulated arms with dedicated depositors/feeders (see passive-fixturing discussion in [`UNRESOLVED.md`](./UNRESOLVED.md)) and reserve robots for stages where dexterity is unavoidable.

---

## 4. Core Hardware Sub-Vendors Underneath Any Build

Regardless of which integrator builds the cell, key underlying hardware typically comes from specialized OEMs:

- **Washdown Robotic Arms (Food Production):** **Stäubli (HE — Humid Environment)**, **ABB (Washdown IRB / FlexPicker)**, or **Fanuc (Food-Grade)** for IP69K/high-care food environments.
- **R&D Bench Arms (Dry Prototypes Only):** **Universal Robots (UR)**, **KUKA**, or **Franka Robotics** for dry Phase 1 bench prototyping before committing to washdown hardware.
- **ATCs & 6-Axis F/T Sensors:** **ATI Industrial Automation** or **Schunk** *(note the IP69K caustic washdown feasibility caveat for 12-tool ATCs documented in [`UNRESOLVED.md`](./UNRESOLVED.md#4-food-grade-sanitation-ip69k-allergen-reality--thermal-co-location)).*

---

## 5. Recommended Delivery Models

| Objective | Recommended Delivery Model | Primary Partners | Key Trade-Off |
| :--- | :--- | :--- | :--- |
| **Prove exact RoboPBJ architecture** *(Phase 1 PB&J → Phase 3 Pilot with ROS 2 + `ctrlX CORE` + ER 2)* | **Two-Partner R&D Consortium** | **PickNik Robotics** *(or SwRI / Intrinsic)* for ROS 2, MoveIt 2, force control & ER 2 **+** a **Bosch Rexroth Certified Solution Partner** for `ctrlX CORE`, `ctrlX SAFETY` (FSoE), mechanics & ISO 10218 sign-off | Best fidelity to the 4-layer stack; requires clear interface ownership across the `ctrlX Data Layer` boundary |
| **Ship high-volume commercial sandwiches/wraps quickly** | **Turnkey Food-Automation OEM** | **Grote Company**, **JLS Automation**, or **Chef Robotics** | Fastest path to FDA/USDA/IP69K production; trades away custom multi-arm ROS 2 / ATC experimentation |
| **Multi-site industrial fleet rollout** | **Tier-1 SI + Robotics Software Partner** | **JR Automation** or **ATS Automation** **+** **PickNik / Intrinsic** | Highest upfront CapEx and program overhead, but strongest cabinet, safety, service, and replication capability |
