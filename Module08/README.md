# Module 08 – Final Project: Motion Pool

**HSBI · Sensorik und Aktorik · WS 2026/27**

[Portfolio](../README.md) · [Final Team Project](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/main/Module08/README.md) · [Second Game Prototype](https://github.com/HaochengFeng1217/sensors-portfolio/tree/main/Module08) · [Reflection](../Reflections/ref08.md)

## Project Overview

**Project Name:** Motion Pool  
**Project Type:** Motion-Controlled 3D Chinese Eight-Ball Game  
**Team Size:** Four members

In this final project, we combined the knowledge acquired throughout Modules 01–07 to develop an interactive system integrating sensors, actuators, communication technologies, and software.

We developed a virtual billiards game that allows players to control a virtual cue through physical movements using an M5StickS3.

During the development process, our team explored two different game implementations. Following feedback from our professor, we worked towards combining their advantages into one unified system.

## Learning Goals

- **System Integration:** Combine sensors, actuators, communication interfaces, and software.
- **Motion Recognition:** Process acceleration and angular velocity data for aiming and strike detection.
- **Software Development:** Develop an interactive 3D gaming environment.
- **System Evaluation:** Investigate sensor characteristics, communication performance, and system reliability.
- **Team Collaboration:** Coordinate development activities and integrate different technical solutions.

## Study Log

### 1. Project Story

Felix Gao is a university student who is passionate about billiards. He regularly watches professional snooker tournaments, and his idol is Ronnie O'Sullivan. Inspired by his performances, Felix enjoys playing billiards and wants to continuously improve his skills.

However, there are no billiard halls near his university, and his student dormitory does not have enough space for a real billiard table.

Although traditional computer billiard games are available, controlling a virtual cue with a mouse and keyboard lacks the natural movements and immersive experience of real billiards.

To overcome these limitations, we developed Motion Pool, an interactive, motion-controlled 3D billiards game based on Chinese Eight-Ball.

The objective is to allow Felix to enjoy billiards in his dormitory without requiring a physical billiard table.

### 2. Initial Concept and Project Planning

Our initial concept was to use the M5StickS3 as a motion controller for a virtual billiard cue.

The integrated BMI270 accelerometer and gyroscope provide motion data for strike detection, shot intensity estimation, and aiming direction control.

The wider team project also incorporates a HUB75 LED matrix for displaying the striking status and score.

### 3. Initial Development with Unreal Engine 5

During the initial development phase, I explored Unreal Engine 5 as a possible platform for the virtual billiards game.

My development activities included:

- Searching for suitable 3D billiard models.
- Preparing and separating models using Blender.
- Converting Blender models into FBX files.
- Importing billiard tables, balls, and cues into Unreal Engine 5.
- Correcting model dimensions and scale.
- Creating materials and exploring game physics.

Although Unreal Engine 5 provided advanced rendering capabilities, this approach required considerable manual effort in model preparation, material configuration, and game development.

Considering the available project time and the main objectives of the course, we eventually discontinued this approach and adopted an AI-assisted software development workflow.

### 4. Development of Two Game Prototypes

Our four-person project team divided into two smaller groups to explore two alternative game implementations.

Both prototypes were developed with the same overall objective but followed different technical approaches and development decisions.

Together with Haocheng Feng, I participated in developing the second game platform.

| Development Stage | Documentation |
|---|---|
| Second Game Prototype – Haocheng Feng and me | [Second Game Repository](https://github.com/HaochengFeng1217/sensors-portfolio/tree/main/Module08) |
| Final Integrated Project – All four team members | [Final Team Project](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/main/Module08/README.md) |

### 5. AI-Assisted Development of the Second Game

Together with Haocheng Feng, I participated in developing an alternative browser-based gaming platform using AI-assisted software development.

Instead of manually preparing every 3D asset, we used programmatically generated models and an interactive browser-based environment.

Our development activities included:

- AI-assisted software development.
- Procedural 3D modelling.
- Interactive game interface development.
- Billiard physics simulation.
- Motion controller integration.
- Hardware and software debugging.
- Functional testing and iterative improvements.

Compared with the original Unreal Engine 5 approach, this workflow reduced manual development effort and allowed us to focus more directly on sensor integration and interactive functionality.

[Second Game Implementation](https://github.com/HaochengFeng1217/sensors-portfolio/tree/main/Module08)

### 6. Game Comparison and Final Integration

Both development groups produced game prototypes with different strengths and limitations.

Following feedback from our professor, we decided to combine the advantages of both implementations into one unified game.

The integration process focused on:

- Combining useful features from both platforms.
- Establishing consistent communication interfaces.
- Improving motion-based game interaction.
- Maintaining stable game physics.
- Integrating physical LED feedback.
- Providing a consistent user experience.

The final project represents the collaborative work of all four team members.

[Final Team Project Documentation](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/main/Module08/README.md)

## Second Game Features

| Feature | Description |
|---|---|
| Single-player mode | Individual billiards practice |
| Two-player mode | Local gameplay using one shared controller |
| Classic theme | Traditional billiard environment |
| Cyberpunk theme | Futuristic visual environment |
| Motion control | Physical aiming and striking movements |
| Shot intensity | Game power estimated from motion data |
| Aim guide | Visual prediction of the shot direction |
| Scoreboard | Player scores and game statistics |
| Foul detection | Feedback based on the implemented game rules |
| Keyboard and mouse | Alternative control method |

### Game Demonstration

| Classic Mode | Cyberpunk Mode |
|---|---|
| ![Classic Mode](https://raw.githubusercontent.com/HaochengFeng1217/sensors-portfolio/main/Module08/docs/evidence/safari-classic-cue.jpg) | ![Cyberpunk Mode](https://raw.githubusercontent.com/HaochengFeng1217/sensors-portfolio/main/Module08/docs/evidence/safari-cyberpunk-break.jpg) |

- [Game Demonstration Video](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module08/docs/evidence/motion-pool-walkthrough.mp4)
- [Gameplay Documentation](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module08/docs/gameplay.md)

## System Architecture

### Hardware Components

| Component | Function |
|---|---|
| M5StickS3 | Motion controller |
| BMI270 Accelerometer | Strike detection and shot intensity estimation |
| BMI270 Gyroscope | Aiming direction control |
| ESP32 MiniKit | Communication in the wider team hardware system |
| HUB75 LED Matrix | Physical strike status and score feedback |
| External Power Supply | LED matrix power supply |

### Software and Communication

| Technology | Function |
|---|---|
| Three.js | 3D visualization |
| cannon-es | Physics simulation |
| JavaScript | Game logic and interaction |
| USB Serial | Wired controller communication |
| Direct Wi-Fi / TCP | Wireless controller communication |
| ESP-NOW | Communication in the wider team hardware system |
| WebSocket | Local software communication |
| AI-Assisted Development | Software implementation and rapid prototyping |

The second browser-based implementation supports both USB and Direct Wi-Fi communication with the M5StickS3.

The MiniKit, ESP-NOW, and HUB75 feedback system belongs to the wider team hardware setup and is separate from the documented direct-computer implementation.

## Measurement and System Evaluation

The following measurements were documented during the development and evaluation of the second game platform.

### 1. Communication Performance

We compared USB and Direct Wi-Fi communication using recorded controller data.

| Measurement | USB | Direct Wi-Fi |
|---|---:|---:|
| Valid frames | 2,880 | 3,000 |
| Receive rate | 48.00 Hz | 49.99 Hz |
| 95th percentile frame gap | 30 ms | 35 ms |
| Maximum frame gap | 31 ms | 151 ms |
| Gaps above 100 ms | 0 | 9 |
| Missing sequence numbers | 0 | 0 |

Both measurements covered one-minute recording sessions under different, uncontrolled movement conditions.

Direct Wi-Fi achieved a slightly higher receive rate but exhibited larger variations in frame arrival intervals.

These measurements describe communication timing rather than complete gesture-to-screen latency.

[Detailed System Measurements](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module08/docs/live-validation-2026-12-16.md#system-measurement)

### 2. Aiming Characterization

The aiming algorithm was evaluated using recorded USB movements.

For a nominal 30° rotation to the right, the following results were obtained across five attempts:

| Measurement | Result |
|---|---:|
| Reference angle | 30° |
| Mean measured angle | 26.77° |
| Mean deviation | −3.23° |
| Sample standard deviation | 2.13° |

The results indicate that aiming accuracy can be affected by sensor drift, manual alignment, tilt, and motion processing.

The sample standard deviation describes repeatability rather than complete measurement uncertainty.

[Detailed Aiming Characterization](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module08/docs/aim-characterization.md)

### 3. Failure Analysis

During wireless gameplay testing, we observed an unsuccessful strike detection.

The game initially entered the BACKSWING state but subsequently returned to READY without registering a shot. The shot count remained unchanged.

The exact cause could not be established because the unsuccessful movement could not be matched to the corresponding raw sensor data.

This observation demonstrates the need for further improvements in wireless communication stability and motion recognition.

[Failure Analysis](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module08/docs/live-validation-2026-12-16.md#observed-failure) · [Failure Video](https://github.com/HaochengFeng1217/sensors-portfolio/blob/main/Module08/docs/evidence/2026-12-16-wifi-missed-stroke.mp4)

## Personal Contribution

Together with Haocheng Feng, I contributed primarily to the development of the second game platform.

My main contributions included:

- Exploring Unreal Engine 5 and Blender during the initial development phase.
- Preparing, converting, and importing 3D models.
- Participating in AI-assisted development of the second game platform.
- Contributing to software implementation and functional improvements.
- Participating in hardware and software debugging.
- Testing the interaction between the motion controller and the virtual game.
- Reviewing the final project requirements provided by our professor.
- Providing suggestions regarding system functionality, integration, and evaluation.
- Helping the team review its development progress and identify remaining tasks.
- Participating in discussions about integrating both game implementations.

## Project Repositories and Evidence

### Final Team Project

This repository documents the collaborative final project developed by all four team members.

- [Final Project – Motion Pool](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/main/Module08/README.md)

### Second Game Prototype

This repository documents the alternative game platform developed by Haocheng Feng and me.

- [Module 08 – Second Game Prototype](https://github.com/HaochengFeng1217/sensors-portfolio/tree/main/Module08)
- [Game Source Code](https://github.com/HaochengFeng1217/sensors-portfolio/tree/main/Module08/game)
- [Firmware](https://github.com/HaochengFeng1217/sensors-portfolio/tree/main/Module08/firmware)
- [Technical Documentation](https://github.com/HaochengFeng1217/sensors-portfolio/tree/main/Module08/docs)
- [Project Slides](https://github.com/HaochengFeng1217/sensors-portfolio/raw/refs/heads/main/Module08/docs/MotionPool_HSBI_Module08.pptx)

## Conclusion

Motion Pool demonstrates how motion sensors, interactive software, communication technologies, and physical feedback can be combined into a virtual gaming experience.

Throughout this project, we explored different development approaches, applied AI-assisted engineering methods, evaluated sensor and communication performance, and worked towards integrating two independently developed game prototypes into one common system.
