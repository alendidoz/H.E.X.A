# H.E.X.A. — AI-Powered Hexapod Assistant

<p align="center">
  <strong>Hyper Speed Multi Tasks Hexapod</strong>
  <br>
  An autonomous, intelligent and versatile robotic assistant.
</p>

---

## 1. Overview

**H.E.X.A.** is a personal robotics project focused on the development of an autonomous hexapod robot powered by artificial intelligence.

The objective is to design and build a six-legged robotic assistant capable of navigating complex indoor environments, interacting with its surroundings and understanding visual information through embedded AI.

Unlike conventional wheeled robots, H.E.X.A. aims to use a legged locomotion system to overcome obstacles and navigate environments that are difficult to access, including stairs.

The project combines mechanical engineering, electronics, robotics, computer vision, artificial intelligence and simulation.

**The ultimate goal is to create an autonomous robotic assistant capable of perceiving, understanding and interacting with its environment.**

## 2. Main Objectives

H.E.X.A. is being developed around five main objectives:

- **Autonomous Navigation:** Move independently through indoor environments.
- **Legged Locomotion:** Use six articulated legs to navigate uneven surfaces and stairs.
- **Computer Vision:** Perceive and interpret the surrounding environment using cameras and AI.
- **Artificial Intelligence:** Process visual information, understand the environment and make decisions.
- **Human-Robot Interaction:** Provide an intuitive way to communicate and interact with the robot.

## 3. Robot Architecture

The robot will be divided into several interconnected subsystems.

| Subsystem | Purpose |
|---|---|
| Mechanical | Frame, legs, joints and structural components |
| Electronics | Power management, sensors and actuators |
| Locomotion | Gait generation, balance and movement control |
| Computer Vision | Image acquisition and environmental perception |
| Artificial Intelligence | Scene understanding and decision-making |
| Navigation | Path planning and obstacle avoidance |
| Communication | Human-robot interaction and remote control |

### Mechanical Design

The initial prototype will feature a six-legged configuration (hexapod).

The mechanical structure will be designed using Blender and manufactured primarily through 3D printing.

Key design considerations:
- Lightweight and rigid structure.
- Modular components.
- Articulated legs.
- Accessible electronics compartments.
- Mechanical stability and weight distribution.

### Electronics and Hardware

The electronic architecture will be selected according to computational requirements, power consumption and cost.

Potential components include:
- Embedded computing platform.
- Microcontroller for low-level control.
- Servomotors for leg articulation.
- RGB camera and potentially depth sensors.
- IMU for orientation and movement measurements.
- Battery and power management system.

### Artificial Intelligence

AI will be an important part of H.E.X.A.'s autonomy.

Potential capabilities:
- Object detection and recognition.
- Scene understanding.
- Obstacle detection.
- Environmental perception.
- Autonomous decision-making.

The objective is to prioritize efficient onboard processing while keeping computational latency as low as possible.

## 4. Software & Technologies

The following technologies are being considered for development.

| Technology | Application |
|---|---|
| Python | Main development language |
| Blender | 3D modeling and mechanical design |
| NVIDIA Isaac Sim | Robotics simulation |
| NVIDIA Isaac Lab | Robot learning and simulation |
| NumPy | Numerical computations |
| ROS 2 (under consideration) | Robotics middleware |
| Git / GitHub | Version control and project management |

*The final technology stack remains subject to experimentation and hardware constraints.*

## 5. Development Roadmap

The project will be developed progressively, starting with simulation and moving towards a physical prototype.

### Phase 1 — Research & Design
- [x] Define the project concept.
- [x] Choose a hexapod configuration.
- [ ] Define mechanical requirements.
- [ ] Establish a preliminary hardware budget.
- [ ] Define the system architecture.

### Phase 2 — 3D Modeling
- [ ] Design the main robot chassis in Blender.
- [ ] Design the six articulated legs.
- [ ] Define joint configurations.
- [ ] Integrate electronic compartments.
- [ ] Prepare the model for simulation.

### Phase 3 — Simulation
- [ ] Import the robot into NVIDIA Isaac Sim.
- [ ] Configure the robot's joints and actuators.
- [ ] Implement basic locomotion.
- [ ] Test different walking patterns.
- [ ] Experiment with obstacle navigation.
- [ ] Investigate stair climbing.

### Phase 4 — Electronics & Hardware
- [ ] Select the embedded computing platform.
- [ ] Select the microcontroller.
- [ ] Choose servomotors and sensors.
- [ ] Design the power distribution system.
- [ ] Assemble the first physical prototype.

### Phase 5 — Software & Artificial Intelligence
- [ ] Implement low-level motor control.
- [ ] Develop the locomotion controller.
- [ ] Integrate the camera system.
- [ ] Implement computer vision.
- [ ] Develop obstacle detection.
- [ ] Implement autonomous navigation.
- [ ] Optimize onboard AI inference.

### Phase 6 — Integration & Testing
- [ ] Integrate all hardware and software systems.
- [ ] Test autonomous indoor navigation.
- [ ] Evaluate obstacle traversal.
- [ ] Test stair climbing.
- [ ] Optimize autonomy, reliability and energy consumption.

## 6. Project Structure

The repository is organized to separate documentation, mechanical design, electronics, software and simulation.

```text
H.E.X.A/
│
├── README.md
│
├── Documentation/
│   ├── Project_Overview/
│   ├── Architecture/
│   ├── Mechanical/
│   ├── Electronics/
│   ├── Artificial_Intelligence/
│   └── Testing/
│
├── Mechanical/
│   ├── Blender/
│   ├── STL/
│   └── Renders/
│
├── Electronics/
│   ├── Schematics/
│   ├── Components/
│   └── PCB/
│
├── Software/
│   ├── Control/
│   ├── Locomotion/
│   ├── Computer_Vision/
│   ├── Navigation/
│   └── AI/
│
├── Simulation/
│   ├── Isaac_Sim/
│   └── Isaac_Lab/
│
└── Resources/
    ├── Images/
    ├── Datasheets/
    └── References/
```

## 7. Project Status

**Current stage:** Initial design and research.

The project is currently focused on mechanical design, 3D modeling and the preparation of a simulation environment.

The first major milestone is to create a complete 3D model of the hexapod in Blender and successfully import it into NVIDIA Isaac Sim.

## 8. Long-Term Vision

H.E.X.A. is intended to evolve beyond a simple remotely controlled robot.

The long-term vision is to develop a fully autonomous robotic assistant capable of:

- Exploring and mapping indoor environments.
- Navigating stairs and complex surfaces.
- Recognizing objects and environmental features.
- Understanding its surroundings through AI.
- Making autonomous decisions.
- Interacting naturally with humans.

Each development phase will bring the project closer to this objective.

---

**H.E.X.A. — Beyond conventional robotics.**

*Designed, developed and engineered as a personal robotics project.*
