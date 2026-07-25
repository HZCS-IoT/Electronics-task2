# Electronics-task2

### Arduino Robot Control & Obstacle Avoidance System
**L293D · HC-SR04 · SG90 Servo · 4× DC Motors**

![Arduino](https://img.shields.io/badge/Arduino-Uno-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![C++](https://img.shields.io/badge/Language-C%2B%2B-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![Tinkercad](https://img.shields.io/badge/Simulation-Tinkercad-FF6600?style=for-the-badge)

> **Repository:** [HZCS-IoT/Electronics-task2](https://github.com/HZCS-IoT/Electronics-task2)  
> Smart Methods — Electronics Task 2 · Tinkercad simulation + Arduino source code

---

## 📋 Project Overview

| Part | File | Description |
|------|------|-------------|
| **Part 1** | [`part1.code`](part1.code) | Control **4 DC motors** via **L293D** — forward, backward, and turning |
| **Part 2** | [`part2.code`](part2.code) | **HC-SR04** distance sensor + **SG90 servo** scanning (no motors) |
| **Part 3** | [`part3.code`](part3.code) | **Full system** — motors + sensor + servo with obstacle avoidance |

---

## 📁 Repository Files

| File | Type | Description |
|------|------|-------------|
| [`part1.code`](part1.code) | Arduino Code | Part 1 — DC Motors |
| [`part2.code`](part2.code) | Arduino Code | Part 2 — Ultrasonic + Servo |
| [`part3.code`](part3.code) | Arduino Code | Part 3 — Full Integrated System |
| [`part1 pic.png`](part1%20pic.png) | Image | Part 1 circuit screenshot |
| [`part2 pic.png`](part2%20pic.png) | Image | Part 2 circuit screenshot |
| [`part1.mp4`](part1.mp4) | Video | Part 1 demo |
| [`part2.mp4`](part2.mp4) | Video | Part 2 demo |
| [`all.mp4`](all.mp4) | Video | Full system demo |

---

## 🧰 Hardware Components

| Component | Qty | Used In |
|-----------|-----|---------|
| Arduino Uno | 1 | All parts |
| L293D Motor Driver IC | 2 | Part 1, Part 3 |
| DC Motor | 4 | Part 1, Part 3 |
| HC-SR04 Ultrasonic Sensor | 1 | Part 2, Part 3 |
| SG90 Micro Servo | 1 | Part 2, Part 3 |
| 9V Battery / Power Supply | 1 | Part 1, Part 3 |
| Breadboard & Jumper Wires | — | All parts |

---

## 🏎️ Part 1 — DC Motors Control

**Source code:** [`part1.code`](part1.code)

Controls **4 DC motors** through **2× L293D ICs**. Each L293D drives 2 motors.

### Motion Sequence

| Step | Action | Duration |
|------|--------|----------|
| 1 | Move **forward** (all 4 motors) | 30 seconds |
| 2 | Move **backward** (all 4 motors) | 60 seconds |
| 3 | **Alternate turning** right / left | 60 seconds (3 s right → 3 s left) |

### Circuit Diagram

![Part 1 — DC Motors + L293D Circuit](part1%20pic.png)

### Demo Video

<video src="part1.mp4" controls width="700"></video>

> [▶ Watch Part 1 Demo (part1.mp4)](part1.mp4)

### Tinkercad Simulation

🔗 **[Open Part 1 on Tinkercad](https://www.tinkercad.com/things/0KOBHIjT4Ul-task-3-part1?sharecode=DVY-cpgKchFDSWTpJXq5FfilNA7AKz8hDBas8nD7LFI)**

---

## 📡 Part 2 — Ultrasonic Sensor & Servo Motor

**Source code:** [`part2.code`](part2.code)

Uses **HC-SR04** to measure distance and **SG90 servo** to scan the environment.

### Behavior

1. Ultrasonic sensor continuously reads forward distance.
2. When obstacle **≤ 10 cm** is detected:
   - Servo rotates **left (30°)** and measures distance.
   - Servo rotates **right (150°)** and measures distance.
   - Servo returns to **center (90°)**.

### Circuit Diagram

![Part 2 — Ultrasonic + Servo Circuit](part2%20pic.png)

### Demo Video

<video src="part2.mp4" controls width="700"></video>

> [▶ Watch Part 2 Demo (part2.mp4)](part2.mp4)

### Tinkercad Simulation

🔗 **[Open Part 2 on Tinkercad](https://www.tinkercad.com/things/4GhmjgGehtX-ultrasonic-and-servo-only)**

---

## 🤖 Part 3 — Integrated Full System

**Source code:** [`part3.code`](part3.code)

Combines **Part 1 (motors)** and **Part 2 (sensor + servo)** into one autonomous robot.

### Logic Flow

```
Move Forward
     │
     ▼
Distance ≤ 10 cm? ──No──► Continue
     │
    Yes
     ▼
Stop → Servo Scan (L/R) → Reverse → Turn → Resume
```

When an obstacle is within **10 cm**, the robot **stops**, **scans** with the servo, **reverses**, and **changes direction**.

### Demo Video

<video src="all.mp4" controls width="700"></video>

> [▶ Watch Full System Demo (all.mp4)](all.mp4)

### Tinkercad Simulation

🔗 **[Open Full System on Tinkercad](https://www.tinkercad.com/things/1xeUxrx42ok-copy-of-task-3-part1)**

---

## ⚡ Pin Configuration

### L293D — DC Motors (Part 1 & 3)

| Motor | EN (PWM) | IN1 | IN2 | L293D Chip |
|-------|----------|-----|-----|------------|
| M1 — Front Left | 3 | 12 | 4 | #1 |
| M3 — Back Left | 5 | 7 | 8 | #1 |
| M2 — Front Right | 11 | 13 | 2 | #2 |
| M4 — Back Right | 6 | 10 | 9 | #2 |

### HC-SR04 & Servo

| Component | Part 2 Pins | Part 3 Pins |
|-----------|-------------|-------------|
| TRIG | 9 | A0 |
| ECHO | 10 | A1 |
| Servo Signal | 6 | A2 |

---

## 🚀 How to Use the Code

1. Open **[Tinkercad](https://www.tinkercad.com)** simulation for the desired part.
2. Click **Code → Text**.
3. Copy the contents of the matching file:
   - Part 1 → [`part1.code`](part1.code)
   - Part 2 → [`part2.code`](part2.code)
   - Part 3 → [`part3.code`](part3.code)
4. Paste into Tinkercad and press **Start Simulation** ▶.

For **Arduino IDE**: rename `part1.code` → `part1.ino` (folder name must match file name).

---

<p align="center">
  <sub>Electronics-task2 · Smart Methods · Arduino + Tinkercad</sub>
</p>
