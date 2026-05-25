# VR Cognitive Training Maze

[![Unity](https://img.shields.io/badge/Unity-6000.x-black?style=flat&logo=unity&logoColor=white)](https://unity.com/)
[![C#](https://img.shields.io/badge/C%23-239120?style=flat&logo=c-sharp&logoColor=white)](https://docs.microsoft.com/en-us/dotnet/csharp/)
[![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![Meta Quest](https://img.shields.io/badge/Meta_Quest-0467DF?style=flat&logo=meta&logoColor=white)](https://www.meta.com/quest/)
[![Status](https://img.shields.io/badge/Status-In_Development-orange?style=flat)]()

A VR cognitive training application for Meta Quest built in Unity/C#, designed for high-performance athletes. Players navigate procedurally generated mazes with configurable complexity, while the system records cognitive performance metrics in the background.

Developed in collaboration with sports psychologist **Lic. Adriel Levi**.

---
![Python maze generator — parameters and console visualization](screenshots/python_generator.png)
*Python generator: configured parameters and maze preview in console*

![Unity scene — maze from above (Scene view) and player perspective (Game view)](screenshots/unity_maze.png)
*Unity: top-down layout (Scene) and first-person view (Game)*

## Concept

The application is designed as a tool for cognitive training and assessment in athletes. The maze format provides a controlled, repeatable environment where difficulty can be tuned precisely — from a simple open layout to a dense, disorienting structure — allowing the psychologist to define specific training protocols for each session.

The long-term vision includes **real-time biofeedback integration**: measuring the player's stress levels during the session and dynamically adjusting the maze difficulty, distractor intensity, and available aids in response — creating an adaptive training experience.

---

## System Architecture

The project is split into two interconnected components:

### Python — Maze Generator
A CLI tool (with a graphical UI in development) that procedurally generates mazes and exports them as structured text files consumed by Unity.

**Configurable parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `width` / `height` | Integer | Maze dimensions |
| `seed` | Integer / random | Reproducible generation or fully random |
| `dead_end_factor` | 0.0 – 1.0 | Controls the density of dead ends |
| `loop_factor` | 0.0 – 1.0 | Controls how many paths connect back to each other |
| `entrance` | N / S / E / W / random| Wall where the entrance is placed |
| `opposite_exit` | Boolean | Forces exit to the wall opposite the entrance |
| `output_filename` | String | Name of the exported file |

Both entrance and exit are always placed on the outer walls of the maze.

### Unity — VR Application
Reads the generated maze file, assembles the level geometry at runtime using custom assets modeled in **Blender**, and runs the VR experience on Meta Quest.

**Movement system:**
- Joystick locomotion: forward/backward movement, head-directed turning
- Physical roomscale walking *(in development)*

**Background metrics recorded per session:**
- Total completion time
- Time spent stationary
- Number of times the player revisited the same path
- Full path traced through the maze

---

## Planned Features

The following are designed and planned for upcoming development phases, roughly in order:

**WiFi communication layer (Python ↔ Unity)**
A local-network connection so the clinician's interface can push new maze layouts directly to the headset without needing to recompile — and interact with an active session in real time.

**Clinician UI (Python)**
A graphical interface for the psychologist/operator that goes beyond parameter configuration. Will include:
- Real-time view of the player's path through the maze (top-down map)
- Live first-person view from the player's perspective
- Real-time controls: trigger distractors, grant powerups, modify difficulty mid-session
- Post-session results dashboard with graphs and performance indicators

**In-game mechanics**
- Distractors to challenge focus and attention
- Powerups and aids: extra time, partial map reveal, brief top-down view of the maze

**Biofeedback integration**
Physiological stress measurement during the session, used to dynamically adapt maze difficulty, distractor intensity, and available aids — creating a closed-loop adaptive training experience.

---

## Tech Stack

- **VR Engine**: Unity (C#) with Meta XR SDK — Meta Quest
- **Maze Generation**: Python
- **3D Assets**: Blender
- **Communication**: Local WiFi network (Python ↔ Unity) *(in development)*

---

## Team

| Name | Role |
|------|------|
| **Lucio Sepúlveda** | VR developer — Unity/C#, maze importer, scene architecture |
| **Joaquín Aguirre** | Developer — co-developer |
| **Lic. Adriel Levi** | Sports Psychologist — training protocols, cognitive requirements |
| **Luciano Cassano** | Graphic Designer — visual design |

---

## Project Status

| Component | Status |
|-----------|--------|
| Maze generator (Python) with all parameters | Functional |
| Maze importer in Unity (TXT → 3D geometry) | Functional |
| VR environment & joystick locomotion | Functional |
| Background session metrics | In development |
| Physical roomscale walking | In development |
| WiFi communication layer | Planned |
| Clinician UI (Python) | Planned |
| In-game distractors & powerups | Planned |
| Biofeedback integration | Planned |

---

> **Note on code availability**: This repository contains documentation only. The source code is not publicly available as the project is under active collaborative development.
