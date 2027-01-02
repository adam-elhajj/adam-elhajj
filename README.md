# Adam El Hajj

**Electrical Engineering Co-op @ University of Windsor (Class of 2029)** — control systems and embedded systems. I build the software that keeps autonomous machines safe: closed-loop control, real-time safety logic, and the hardware it runs on.

Portfolio: [adam-elhajj.github.io](https://adam-elhajj.github.io/) · [LinkedIn](https://www.linkedin.com/in/adam-elhajj) · elhajj6@uwindsor.ca

**Targeting:** Summer 2027 co-op in control systems, embedded firmware, or robotics — Windsor-Essex or remote.

## What I'm working on
- **Robotics Engineer @ MobiBot Technologies** — dynamic obstacle detection and intention prediction for an autonomous wheelchair (ROS 2, LiDAR)
- **Research Assistant @ AIRC** (UWindsor Autonomous Intelligent Robotics Center) — autonomous wheelchair platform
- **Co-Founder & VP @ Lancer Autonomous Robotics Club** — 84 members, 5 subteams, humanoid competition (CHRC 2027) and UAV (AEAC) programs

## Stack
- **Control:** pure-pursuit path tracking, PID, state machines with hysteresis, watchdog/fault-latch safety logic, MATLAB
- **Embedded:** C/C++, Python, ESP32, CAN 2.0, LiDAR, ROS 2, Gazebo
- **ML/AI:** PyTorch, sequence modelling, pedestrian trajectory prediction, bootstrap confidence intervals
- **Hardware:** Altium Designer, KiCad, LTspice, PCB design and bring-up, power electronics

## Featured projects
- [Autonomous VCU/BMS Sim](https://github.com/adam-elhajj/autonomous-vcu-bms-sim) — EV safety simulator in the browser: pure-pursuit steering, Thevenin battery model, 50 Hz VCU/BMS safety machine with watchdog and fault latching, 56/56 tests. [Live demo](https://adam-elhajj.github.io/autonomous-vcu-bms-sim/)
- [Pedestrian Trajectory Prediction (Social LSTM)](https://github.com/adam-elhajj/social-lstm-pedestrian-prediction) — PyTorch reproduction, leave-one-scene-out across 5 ETH/UCY scenes (observe 3.2 s, predict 4.8 s, n=25,815); heading-canonicalized v2 cut ADE 0.828→0.578 m, honestly behind vanilla LSTM (0.548 m) and constant velocity (0.569 m); 33.5 ms p50 CPU latency for 10 pedestrians, with ablations, bootstrap CIs, model card, and failure modes. [LinkedIn post](https://www.linkedin.com/feed/update/urn:li:activity:7545039909804261376/)
- [3-Node CAN 2.0 Simulation](https://github.com/adam-elhajj/3-node-can-simulation) — bitwise arbitration demo and bus-load measurement at 500 kbps, browser + python-can
- [GridPulse](https://github.com/adam-elhajj/gridpulse) — EV charger telemetry monitoring and fault mitigation
- [EV Telemetry Monitor](https://github.com/adam-elhajj/ev-telemetry-monitor) — Python telemetry pipeline, 27 tests, 94% coverage, Docker + CI
- [Buck Converter](https://github.com/adam-elhajj/buck-converter-ltspice) — 12V→5V LTspice design, 94.15% simulated efficiency, 3.78 mV ripple
