<p align="center">
  <img src="assets/banner.svg" alt="Adam El Hajj, Electrical Engineering Co-op at the University of Windsor. Controls, robotics and power hardware." width="100%">
</p>

<p align="center">
  <strong>I build safety controllers, embedded firmware and power electronics, and I label every result by how it was validated: physical hardware, simulation, dataset evaluation or automated test.</strong><br>
  <sub>BASc Honours Electrical Engineering Co-op, University of Windsor, Class of 2029 · Robotics Engineer at MobiBot Technologies</sub>
</p>

<p align="center">
  <a href="https://adam-elhajj.github.io/"><img alt="Portfolio" src="https://img.shields.io/badge/PORTFOLIO-OPEN-111111?style=flat-square"></a>
  <a href="https://www.linkedin.com/in/adam-elhajj"><img alt="LinkedIn" src="https://img.shields.io/badge/LINKEDIN-CONNECT-111111?style=flat-square"></a>
  <img alt="Summer 2027 co-op, May to August" src="https://img.shields.io/badge/CO--OP-SUMMER%202027%20MAY--AUG-1D4ED8?style=flat-square">
</p>

**Available Summer 2027 (May to August, four months)** for electrical, embedded systems, controls and automation, robotics or autonomous systems co-op roles in **Windsor-Essex, or remote based in Windsor**. Contact: [elhajj6@uwindsor.ca](mailto:elhajj6@uwindsor.ca) · [LinkedIn](https://www.linkedin.com/in/adam-elhajj) · [Portfolio](https://adam-elhajj.github.io/)

## Selected engineering benchmarks

| System | Measured evidence | Validation boundary |
|---|---|---|
| **Autonomous wheelchair** (MobiBot / AIRC, private code) | 3-second pedestrian forecast error cut **20% to 0.540 m** vs constant velocity; **95 automated tests** passing; LiDAR at **0.73 m**; waypoint navigation in a mapped **38 m x 25 m** space | Simulation (ROS 2 / Gazebo). Not a seated-passenger or road result |
| **Pedestrian trajectory forecasting** | Social LSTM reproduction, leave-one-scene-out, **25,815** ETH/UCY test trajectories, 5 scenes; deterministic ADE **0.578 m**; **33.5 ms p50** CPU inference, 10 pedestrians | Offline dataset evaluation. Not deployed on a chair, not proof of collision avoidance |
| **EV VCU / BMS simulator** | Deterministic **50 Hz** loop, **6-state** safety machine, first-order Thevenin battery model, **56/56 tests**, watchdog trip at **520 ms** against a 500 ms threshold | Browser software simulation and automated tests. Not HIL, not certified, does not control a car |
| **CAN 2.0 simulation** | **500 kbps**, 3 nodes, arbitration `0x100` beats `0x180` at bit 7 and flips when IDs swap; **594 frames in 10 s**, **0.75%** bus load on python-can | Virtual bus plus browser bit-level demo. Not physical CAN hardware |
| **EV telemetry monitor** | IEC 61851 fault thresholds, **200 readings in 1.13 s**, **27 tests**, **94% coverage**, 80% CI coverage gate | Software pipeline on simulated telemetry |
| **Turbo Avenger** (team project) | **±5 cm at 3 m**, **3/3** autonomous deliveries, **$328** budget, dual Arduino + ESP32 control | Physical prototype, team result |
| **Power design** | MIC5317 **5 V to 3.3 V** LDO, 2-layer Altium PCB, ERC/DRC clean; buck converter **3.78 mV peak-to-peak** simulated ripple at 100 kHz | LDO is designed, **not fabricated**. Buck numbers are LTspice simulation |

> Two numbers that look alike are not the same metric: **0.540 m** is a 3-second forecast error from the wheelchair simulation. **0.578 m ADE** is a 4.8-second average displacement error on ETH/UCY data. They are reported separately on purpose.

## Flagship 01: Autonomous mobility and trajectory prediction

**Problem:** slow a powered wheelchair earlier and more smoothly around people, without ever letting a learned prediction own the safety stop.

**What I work on:** ROS 2 Humble autonomy at MobiBot Technologies and UWindsor AIRC. Camera and 2D LiDAR perception, clustering and tracking at the chair's real 0.73 m sensor height, Nav2 waypoint navigation, and a reduce-only speed governor above an independent LiDAR stop layer. Edge compute is Jetson Orin Nano / Raspberry Pi 5 class, with ESP32 and FreeRTOS on the embedded safety interface. Source code for this platform is private research code, so the public, inspectable half of the prediction work is the Social LSTM reproduction below.

<p align="center">
  <img src="https://raw.githubusercontent.com/adam-elhajj/social-lstm-pedestrian-prediction/main/assets/hero.png" alt="Social LSTM forecast compared with ground truth on a real ETH pedestrian trajectory" width="82%">
</p>
<p align="center"><sub>Real ETH trajectory, offline dataset evaluation. This is the public reproduction, not wheelchair footage. Full repo: <a href="https://github.com/adam-elhajj/social-lstm-pedestrian-prediction">social-lstm-pedestrian-prediction</a></sub></p>

**Evidence, with the uncomfortable parts kept in:**

- Wheelchair simulation: 3-second forecast error down 20% to **0.540 m** against a constant-velocity baseline, 95 automated tests passing.
- Social LSTM reproduction (Alahi et al., CVPR 2016): observe 3.2 s, predict 4.8 s, leave-one-scene-out so no test scene influences training. Deterministic ADE: vanilla LSTM **0.548 m**, constant velocity **0.569 m**, Social LSTM **0.578 m** (n = 25,815). Social pooling helps in 3 of 5 scenes and hurts in the densest ones. Best-of-20 sampling gives 0.401 m, labelled in the repo as an oracle-style metric that is not comparable to the deterministic numbers.
- Heading and speed canonicalization took the social model from 0.828 m to 0.578 m ADE. The failed v1 is retained in the repo with its diagnosis.
- Latency: **33.5 ms p50** per call for 10 pedestrians, 1 CPU thread. Jetson latency is unmeasured and not claimed.
- Ablations, bootstrap confidence intervals, failure cases and a model card are in the repo. AI-assisted reproduction, reviewed by me, numbers from saved logs in `results/`.

**Safety boundary:** forecasts are advisory. The governor can only reduce commanded speed, and the hardware LiDAR stop sits outside the learned path.

## Flagship 02: EV VCU / BMS safety-control simulation

**Problem:** exercise supervisory vehicle control and battery behaviour under obstacle, cross-traffic and fault conditions, with deterministic logic a reviewer can run.

<p align="center">
  <img src="https://raw.githubusercontent.com/adam-elhajj/autonomous-vcu-bms-sim/main/assets/still-cruise.png" alt="VCU BMS simulator screenshot: top-down driving view with live speed, battery voltage, current and tracking error graphs" width="82%">
</p>
<p align="center"><sub>Actual simulator screenshot. Live demo: <a href="https://adam-elhajj.github.io/autonomous-vcu-bms-sim/">adam-elhajj.github.io/autonomous-vcu-bms-sim</a> · Code: <a href="https://github.com/adam-elhajj/autonomous-vcu-bms-sim">autonomous-vcu-bms-sim</a></sub></p>

- Pure-pursuit steering with predictive yielding. In a 90-second harness run the closest approach was **6.98 m** to a stopped obstacle and **4.97 m** to crossing traffic, against a 4.4 m car length.
- First-order Thevenin battery model: open-circuit voltage by state of charge, series resistance, and an RC polarization branch, so voltage sags under load and recovers in two steps.
- **6-state** safety machine (`FAULT_LATCHED`, `SAFE_STOP`, `THERMAL_DERATE`, `CURRENT_LIMIT`, `VOLTAGE_DERATE`, `NOMINAL`), priority-ordered, every derate with separate enter and exit thresholds so it cannot chatter.
- Deterministic **50 Hz** loop, rendering decoupled. Command watchdog: 500 ms threshold, trip detected at **520 ms**. Faults latch until a person resets them after the fault clears. Restarting the simulation does not clear a latch. Broken or impossible sensor data stops the car instead of reading as healthy.
- **56/56** automated tests run the same code the website runs, plus 4 end-to-end scenarios. Limits are stated in the repo: flat world, simple battery, perfect perception, browser timing, template map.

## Wheelchair system architecture

High-level perception and planning stay separate from deterministic embedded enforcement. The learned predictor never owns the stop path.

```mermaid
flowchart TD
    S["2D LiDAR at 0.73 m + camera"] --> E["Jetson Orin Nano / Raspberry Pi 5<br/>ROS 2 Humble<br/>clustering, tracking, Nav2"]
    E --> P["Trajectory prediction<br/>advisory only"]
    P --> G["Reduce-only speed governor<br/>can lower speed, never raise it"]
    G --> M["ESP32 + FreeRTOS<br/>watchdog and motor control"]
    S --> H["Independent hardware<br/>LiDAR stop override"]
    H --> M
    M --> A["Motor / actuator interface"]

    classDef sensor fill:#F4F4F5,stroke:#71717A,color:#111111;
    classDef compute fill:#EFF6FF,stroke:#1D4ED8,color:#111111;
    classDef safety fill:#FFF7ED,stroke:#C2410C,color:#111111;
    class S,A sensor;
    class E,P compute;
    class G,H,M safety;
```

## Public repositories

Every link below was checked against the live repository. Simulation, dataset and physical results are labelled as what they are.

| Repository | What it demonstrates | Stack |
|---|---|---|
| [autonomous-vcu-bms-sim](https://github.com/adam-elhajj/autonomous-vcu-bms-sim) · [live demo](https://adam-elhajj.github.io/autonomous-vcu-bms-sim/) | 50 Hz VCU/BMS safety machine, Thevenin battery model, watchdog and fault latching, **56/56 tests** (simulation) | JavaScript, Node tests, CI |
| [social-lstm-pedestrian-prediction](https://github.com/adam-elhajj/social-lstm-pedestrian-prediction) | Social LSTM reproduction, ETH/UCY leave-one-scene-out, **0.578 m ADE**, n = 25,815, ablations and failure cases (dataset) | Python, PyTorch, pytest, CI |
| [3-node-can-simulation](https://github.com/adam-elhajj/3-node-can-simulation) | CAN 2.0 arbitration and bus load at **500 kbps**, **594 frames / 10 s**, **0.75% load** (virtual bus) | Python, python-can, browser lab |
| [ev-telemetry-monitor](https://github.com/adam-elhajj/ev-telemetry-monitor) | IEC 61851 EVSE fault pipeline, **200 readings in 1.13 s**, **27 tests**, **94% coverage** | Python, SQLite, Docker, GitHub Actions |
| [gridpulse](https://github.com/adam-elhajj/gridpulse) | EV charger telemetry monitoring and fault mitigation prototype. No measured results on record, stated in its README | Python, TinyDB, Streamlit |
| [buck-converter-ltspice](https://github.com/adam-elhajj/buck-converter-ltspice) | 12 V to 5 V buck at 100 kHz, **3.78 mV peak-to-peak** ripple, CCM waveforms (LTspice simulation) | LTspice |
| [MIC5317-LDO-Regulator-Design](https://github.com/adam-elhajj/MIC5317-LDO-Regulator-Design) | 5 V to 3.3 V LDO, 2-layer PCB, solid ground plane, via stitching, ERC/DRC clean, Gerber X2 exported. **Not fabricated** | Altium Designer |
| [Turbo-Avenger-Mechatronic-System](https://github.com/adam-elhajj/Turbo-Avenger-Mechatronic-System) | Team mechatronic delivery system, dual Arduino + ESP32, **±5 cm at 3 m**, **3/3 deliveries**, $328 (physical) | C++, Arduino, ESP32, CAD |

Portfolio with case studies: [adam-elhajj.github.io](https://adam-elhajj.github.io/)

## Industry, research and physical hardware

Some source is private or the work is hardware-bound. I can walk through architecture, design decisions and shareable evidence in an interview.

| Role | Contribution | Tools |
|---|---|---|
| **Robotics Engineer, MobiBot Technologies** (Sep 2026 to present) | ROS 2 wheelchair autonomy: LiDAR and camera perception, obstacle tracking, intention prediction, reduce-only governor, test documentation. 20% lower 3-second forecast error and 95 tests in simulation | ROS 2, C++, Python, ESP32 |
| **Research Assistant, UWindsor AIRC** | Autonomous wheelchair platform on the VEVOR chassis with Jetson Orin Nano and Raspberry Pi 5: localization, obstacle avoidance, embedded control, Gazebo testing before physical-chair tests | ROS 2 Humble, Gazebo, Nav2 |
| **Electrical Hardware Designer, UWindsor Rover Team** | Rover power and PCB work, **20+ worst-case LTspice simulations** checked against mechanical constraints, soldering workshops | Altium, KiCad, LTspice |
| **Co-Founder and VP, Lancer Autonomous Robotics Club** | Grew LARC to **84 members across 5 subteams**; leading CHRC 2027 humanoid hand and AEAC 2027 systems work | Systems engineering, ROS 2, KiCad |
| **Turbo Avenger, Team 221** | Team Cornerstone Design project: dual-MCU actuator timing and state-machine control for autonomous payload delivery, ±5 cm at 3 m across 3/3 deliveries within a $328 budget | C++, Arduino, ESP32, PWM |

## Technical toolbox

| Area | Tools and methods |
|---|---|
| Controls and robotics | ROS 2 Humble, Gazebo, RViz, Nav2, LiDAR clustering and tracking, Kalman filtering, pure pursuit, PyTorch, MATLAB |
| Embedded and communications | C, C++, Python, ESP32, Arduino, FreeRTOS, CAN 2.0, python-can, SPI, I2C, UART, PWM, watchdogs, fault latching |
| Electrical and power | Altium Designer, KiCad, LTspice, buck and LDO design, Gerber X2, ERC/DRC, oscilloscope, soldering and rework |
| Verification and software | pytest, Node test harnesses, GitHub Actions CI with coverage gates, Docker, Linux, deterministic simulation, bootstrap confidence intervals |

## Contact

Seeking a **four-month Summer 2027 co-op (May to August)** in electrical engineering, embedded systems, controls and automation, robotics or autonomous systems, in Windsor-Essex or remote based in Windsor.

- Email: [elhajj6@uwindsor.ca](mailto:elhajj6@uwindsor.ca)
- Portfolio: [adam-elhajj.github.io](https://adam-elhajj.github.io/)
- LinkedIn: [linkedin.com/in/adam-elhajj](https://www.linkedin.com/in/adam-elhajj)

---

<p align="center"><sub>Adam El Hajj · BASc Honours Electrical Engineering Co-op · University of Windsor · Class of 2029</sub></p>
