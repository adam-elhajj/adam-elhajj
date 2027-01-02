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

**Available Summer 2027 (May to August, four months)** for electrical, embedded systems, controls and automation, robotics or autonomous systems co-op roles in **Windsor-Essex, or remote based in Windsor**.

- **Portfolio:** [adam-elhajj.github.io](https://adam-elhajj.github.io/)
- **LinkedIn:** [linkedin.com/in/adam-elhajj](https://www.linkedin.com/in/adam-elhajj)
- **Email:** [elhajj6@uwindsor.ca](mailto:elhajj6@uwindsor.ca)

## Selected engineering benchmarks

**Autonomous wheelchair** (MobiBot / AIRC, private code)
3-second forecast error cut **20% to 0.540 m** vs constant velocity. **95 tests** passing. LiDAR at **0.73 m**, mapped **38 m x 25 m** space.
*Boundary: simulation. Not a seated-passenger or road result.*

**Pedestrian forecasting** (Social LSTM)
**25,815** ETH/UCY trajectories, 5 scenes. ADE **0.578 m**. **33.5 ms p50** CPU, 10 pedestrians.
*Boundary: offline dataset. Not deployed, not proof of collision avoidance.*

**EV VCU / BMS simulator**
**50 Hz** loop, **6-state** safety machine, Thevenin battery model, **56/56 tests**, watchdog trip **520 ms** vs 500 ms threshold.
*Boundary: browser simulation. Not HIL, not certified.*

**CAN 2.0 simulation**
**500 kbps**, 3 nodes, `0x100` beats `0x180` at bit 7, **594 frames in 10 s**, **0.75%** bus load.
*Boundary: virtual bus. Not physical CAN hardware.*

**EV telemetry monitor**
IEC 61851 thresholds, **200 readings in 1.13 s**, **27 tests**, **94% coverage**.
*Boundary: software pipeline, simulated telemetry.*

**Turbo Avenger** (team, physical)
**±5 cm at 3 m**, **3/3 deliveries**, **$328** budget, dual Arduino + ESP32.

**Power design**
MIC5317 **5 V to 3.3 V** LDO, 2-layer Altium PCB, ERC/DRC clean. Buck ripple **3.78 mV peak-to-peak** at 100 kHz.
*Boundary: LDO not fabricated. Buck is LTspice simulation.*

> Two numbers that look alike are not the same metric: **0.540 m** is a 3-second forecast error from the wheelchair simulation. **0.578 m ADE** is a 4.8-second average displacement error on ETH/UCY data. They are reported separately on purpose.

## Flagship 01: Autonomous mobility and trajectory prediction

**Problem:** slow a powered wheelchair earlier and more smoothly around people, without ever letting a learned prediction own the safety stop.

**What I work on:** ROS 2 Humble autonomy at MobiBot Technologies and UWindsor AIRC. Camera and 2D LiDAR perception, clustering and tracking at the chair's real 0.73 m sensor height, Nav2 waypoint navigation, and a reduce-only speed governor above an independent LiDAR stop layer. Edge compute is Jetson Orin Nano / Raspberry Pi 5 class, with ESP32 and FreeRTOS on the embedded safety interface. Source code for this platform is private research code, so the public, inspectable half of the prediction work is the Social LSTM reproduction below.

<p align="center">
  <img src="https://raw.githubusercontent.com/adam-elhajj/social-lstm-pedestrian-prediction/main/assets/hero.png" alt="Social LSTM forecast compared with ground truth on a real ETH pedestrian trajectory" width="100%">
</p>
Real ETH trajectory, offline dataset evaluation. This is the public reproduction, not wheelchair footage. Full repo: <a href="https://github.com/adam-elhajj/social-lstm-pedestrian-prediction">social-lstm-pedestrian-prediction</a>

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
  <img src="https://raw.githubusercontent.com/adam-elhajj/autonomous-vcu-bms-sim/main/assets/still-cruise.png" alt="VCU BMS simulator screenshot: top-down driving view with live speed, battery voltage, current and tracking error graphs" width="100%">
</p>
Actual simulator screenshot. Live demo: <a href="https://adam-elhajj.github.io/autonomous-vcu-bms-sim/">adam-elhajj.github.io/autonomous-vcu-bms-sim</a> · Code: <a href="https://github.com/adam-elhajj/autonomous-vcu-bms-sim">autonomous-vcu-bms-sim</a>

- Pure-pursuit steering with predictive yielding. In a 90-second harness run the closest approach was **6.98 m** to a stopped obstacle and **4.97 m** to crossing traffic, against a 4.4 m car length.
- First-order Thevenin battery model: open-circuit voltage by state of charge, series resistance, and an RC polarization branch, so voltage sags under load and recovers in two steps.
- **6-state** safety machine (`FAULT_LATCHED`, `SAFE_STOP`, `THERMAL_DERATE`, `CURRENT_LIMIT`, `VOLTAGE_DERATE`, `NOMINAL`), priority-ordered, every derate with separate enter and exit thresholds so it cannot chatter.
- Deterministic **50 Hz** loop, rendering decoupled. Command watchdog: 500 ms threshold, trip detected at **520 ms**. Faults latch until a person resets them after the fault clears. Restarting the simulation does not clear a latch. Broken or impossible sensor data stops the car instead of reading as healthy.
- **56/56** automated tests run the same code the website runs, plus 4 end-to-end scenarios. Limits are stated in the repo: flat world, simple battery, perfect perception, browser timing, template map.

## Wheelchair system architecture

High-level perception and planning stay separate from deterministic embedded enforcement. The learned predictor never owns the stop path.

```mermaid
flowchart LR
    S["2D LiDAR 0.73 m<br/>+ camera"] --> E["Jetson / Pi 5<br/>ROS 2 Humble<br/>tracking, Nav2"]
    E --> P["Trajectory<br/>prediction<br/>advisory only"]
    P --> G["Reduce-only<br/>governor"]
    G --> M["ESP32 + FreeRTOS<br/>watchdog, motors"]
    S --> H["Hardware LiDAR<br/>stop override"]
    H --> M
    M --> A["Motor<br/>interface"]

    classDef sensor fill:#F4F4F5,stroke:#71717A,color:#111111;
    classDef compute fill:#EFF6FF,stroke:#1D4ED8,color:#111111;
    classDef safety fill:#FFF7ED,stroke:#C2410C,color:#111111;
    class S,A sensor;
    class E,P compute;
    class G,H,M safety;
```

## Public repositories

Every link was checked against the live repository. Results are labelled simulation, dataset or physical.

**[autonomous-vcu-bms-sim](https://github.com/adam-elhajj/autonomous-vcu-bms-sim)** · [Live demo](https://adam-elhajj.github.io/autonomous-vcu-bms-sim/)
50 Hz safety machine, Thevenin model, watchdog, fault latching, **56/56 tests**. Simulation. JavaScript, CI.

**[social-lstm-pedestrian-prediction](https://github.com/adam-elhajj/social-lstm-pedestrian-prediction)**
ETH/UCY leave-one-scene-out, **0.578 m ADE**, n = 25,815, ablations, failure cases. Dataset. Python, PyTorch.

**[3-node-can-simulation](https://github.com/adam-elhajj/3-node-can-simulation)**
CAN arbitration and bus load, **500 kbps**, **594 frames / 10 s**, **0.75% load**. Virtual bus. Python, python-can.

**[ev-telemetry-monitor](https://github.com/adam-elhajj/ev-telemetry-monitor)**
IEC 61851 fault pipeline, **200 readings in 1.13 s**, **27 tests**, **94% coverage**. Python, SQLite, Docker.

**[gridpulse](https://github.com/adam-elhajj/gridpulse)**
EV charger monitoring prototype. No measured results on record, stated in its README. Python, Streamlit.

**[buck-converter-ltspice](https://github.com/adam-elhajj/buck-converter-ltspice)**
12 V to 5 V buck, 100 kHz, **3.78 mV peak-to-peak** ripple. LTspice simulation.

**[MIC5317-LDO-Regulator-Design](https://github.com/adam-elhajj/MIC5317-LDO-Regulator-Design)**
5 V to 3.3 V LDO, 2-layer PCB, ERC/DRC clean, Gerber X2. **Not fabricated.** Altium.

**[Turbo-Avenger-Mechatronic-System](https://github.com/adam-elhajj/Turbo-Avenger-Mechatronic-System)**
Team delivery system, **±5 cm at 3 m**, **3/3 deliveries**, $328. Physical. C++, Arduino, ESP32.

**Portfolio:** [adam-elhajj.github.io](https://adam-elhajj.github.io/)

## Industry, research and physical hardware

Some source is private or hardware-bound. I can walk through architecture and shareable evidence in an interview.

**Robotics Engineer, MobiBot Technologies** (Sep 2026 to present)
ROS 2 wheelchair autonomy, perception, tracking, intention prediction, reduce-only governor. 20% lower 3-second forecast error, 95 tests, simulation.

**Research Assistant, UWindsor AIRC**
Wheelchair platform, VEVOR chassis, Jetson Orin Nano and Raspberry Pi 5. Localization, obstacle avoidance, Gazebo before physical tests.

**Electrical Hardware Designer, UWindsor Rover Team**
Power and PCB work, **20+ worst-case LTspice simulations**, soldering workshops.

**Co-Founder and VP, Lancer Autonomous Robotics Club**
**84 members, 5 subteams.** CHRC 2027 humanoid hand and AEAC 2027 systems.

**Turbo Avenger, Team 221**
Team project, dual-MCU actuator timing, ±5 cm at 3 m, 3/3 deliveries, $328 budget.

## Technical toolbox

- **Controls / robotics:** ROS 2 Humble, Gazebo, RViz, Nav2, LiDAR tracking, Kalman filtering, pure pursuit, PyTorch, MATLAB
- **Embedded:** C, C++, Python, ESP32, Arduino, FreeRTOS, CAN 2.0, SPI, I2C, UART, PWM, watchdogs
- **Electrical / power:** Altium, KiCad, LTspice, buck and LDO design, Gerber X2, ERC/DRC, oscilloscope, soldering
- **Verification:** pytest, Node tests, GitHub Actions CI, coverage gates, Docker, Linux, bootstrap confidence intervals

## Contact

Seeking a **four-month Summer 2027 co-op (May to August)** in electrical engineering, embedded systems, controls and automation, robotics or autonomous systems, in Windsor-Essex or remote based in Windsor.

- Email: [elhajj6@uwindsor.ca](mailto:elhajj6@uwindsor.ca)
- Portfolio: [adam-elhajj.github.io](https://adam-elhajj.github.io/)
- LinkedIn: [linkedin.com/in/adam-elhajj](https://www.linkedin.com/in/adam-elhajj)

---

Adam El Hajj · BASc Honours Electrical Engineering Co-op · University of Windsor · Class of 2029
