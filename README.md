# Vortex-Candidates-2026

<p align="center">
  <img src="assets/images/Vortex-X_02.jpeg" width="400" alt="Vortex Robot - Candidates 2026">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Team-Vortex-purple?style=for-the-badge">
  <img src="https://img.shields.io/badge/Competition-Candidates%202026-0057B8?style=for-the-badge">
  <img src="https://img.shields.io/badge/Device-Raspberry%20Pi-red?style=for-the-badge">
  <img src="https://img.shields.io/badge/Language-Python-yellow?style=for-the-badge">
  <img src="https://img.shields.io/badge/Vision%20System-OpenCV-4CAF50?style=for-the-badge">
  <img src="https://img.shields.io/badge/Microcontroller-Arduino-00979D?style=for-the-badge">
</p>

---

## Overview

This repository contains the software developed by **Team Vortex** for the **Candidates 2026** competition, covering **Track A (MAZE)** and **Track B (Levels)**.

The robot uses a **Raspberry Pi, a camera, and an Arduino**. The Raspberry Pi handles navigation logic, information processing, and computer vision, while the Arduino executes robot actions and provides sensor data.

The system uses **Python, OpenCV, and serial communication between the Raspberry Pi and Arduino**, along with calibration tools and tests developed for the competition.

---

## Competition Result

**Team Vortex earned third place at the Candidates 2026 competition.**

<p align="center">
  <img src="assets/images/Vortex-Third-Place-2026.png" alt="Team Vortex celebrating third place at Candidates 2026" width="700">
</p>

---

## Setup

### Clone Repository

Run the following commands on the Raspberry Pi:

```bash
git clone https://github.com/robberto-carlo/Vortex-Candidates-2026.git
cd Vortex-Candidates-2026
```

### Setup Script

The `raspberry/setup.sh` script installs the dependencies required to run the system and reports the installed versions of Python, OpenCV, NumPy, and PySerial.

```bash
cd raspberry
./setup.sh
```

---

## Week 2

During the second week, the foundation of the computer vision system was developed.

<p align="center">
  <img src="assets/images/DetecciónDeObjetos.jpeg" alt="Object detection tests" width="700">
</p>

### Completed

- Initial project configuration.
- Image capture and processing tests with OpenCV.
- Basic camera handling functions.
- Color detection functions.
- HSV segmentation and grayscale thresholding.
- Object detection and coordinate extraction.
- Tests for camera functions.
- ROI and HSV calibration tools.

---

## Week 3

Development continued with the integration of the systems required for **Track A (MAZE)**.

<p align="center">
  <img src="assets/images/DetecciónDeArUco.jpeg" alt="ArUco marker detection" width="700">
</p>

### Completed

- Raspberry Pi development environment setup.
- Dependency installation and verification through `setup.sh`.
- Main MAZE navigation logic.
- ArUco marker detection.
- Serial communication between Raspberry Pi and Arduino.
- Organization of constants and configuration parameters.

---

## Week 4

The first full-system integration tests connected the Raspberry Pi, Arduino, camera, and robot sensors for Track A.

### Completed

- Sensor functionality checks.
- Arduino firmware development.
- Robot movement functions on the Arduino.
- Initial MAZE integration tests between Raspberry Pi and Arduino.
- Initial return-route logic after detecting a red tile.

---

## Week 5

MAZE navigation was tested on the physical track, including robot movement, wall detection, and recognition of maze elements through computer vision.

### Completed

- MAZE navigation and solving tests.
- Wall detection checks using distance sensors.
- Color and ArUco recognition tests with OpenCV.
- Identification and correction of movement and navigation issues.
- Control parameter adjustments.
- Robot centering functions using distance sensors.
- Consecutive-frame processing tests to reduce transient detections.

---

## Week 6

Final testing and adjustments focused on MAZE navigation, turn calibration, and robot positioning relative to walls. Track B sections 1 and 3 were also tested, including ball collection using the camera and intake, and color-based navigation. Further adjustments improved integration between computer vision, sensors, and control systems.

### Completed

- Final MAZE tests and bug fixes.
- Turn calibration.
- Control parameter adjustments.
- Robot centering functions using distance sensors.
- Tests of Track B sections 1 and 3.
- Color detection and ball collection logic adjustments.
- Raspberry Pi and Arduino integration improvements.

---

## Track A - MAZE

The Raspberry Pi reads robot sensor data and determines the next movement direction.

Navigation rules prioritize the directions **RIGHT, FRONT, LEFT, and BACK** according to the selected strategy. The system also stores the route traveled so the robot can return after detecting the maze completion condition.

## Track B - Levels

The navigation software divides the track into three sections. The Raspberry Pi processes camera frames with OpenCV and communicates with the Arduino to control robot movement and read sensors.

- **Section 1:** orange ball detection, visual centering, intake activation, and exit detection using red tiles.
- **Section 2:** work on white and red line detection using regions of interest (ROI).
- **Section 3:** color recognition determines movement direction; green indicates the end of the track.

---

## Raspberry Pi - Arduino Communication

The Raspberry Pi sends commands to the Arduino to control robot actions and request sensor data through a serial connection.

Implemented commands include:

- `MOVE`
- `TURN`
- `GET_SENSOR`
- `LCD`

Command identifiers associate each request with its corresponding response. The communication layer also handles initial connection, communication loss, and Arduino restarts.

---

## Constants and Configuration

Configuration parameters are organized separately from function logic, including:

- Distance thresholds for determining whether a path is clear.
- Movement distance per tile.
- Turn angles.
- Camera capture duration.
- ROI coordinates.
- HSV ranges.
- Grayscale threshold ranges.
- Minimum detection areas.

---

## Vision System

The computer vision system uses OpenCV for color segmentation and ArUco marker detection. Tile processing combines color and marker information when available.

Multiple camera frames are captured over a time interval, and the predominant detection is selected to reduce transient recognition errors.

---

## Color Detection

### HSV

HSV segmentation defines color ranges and generates a mask from the selected values.

### Thresholding

Grayscale thresholding separates image regions according to pixel intensity.

---

## ArUco Detection

Marker detection uses the OpenCV dictionary:

```text
DICT_4X4_50
```

Multiple frames are analyzed over a specified interval. The most frequently observed marker ID is selected to reduce potential false or transient detections.

---

## Calibration

### ROI Calibration

Select a **region of interest (ROI)** directly on the camera image. ROI coordinates are stored as constants for reuse across different parts of the program.

### HSV Calibration

Adjust the following values using trackbars while viewing the camera feed and segmentation mask in real time:

- H Min / H Max.
- S Min / S Max.
- V Min / V Max.

---

## Tests

The project includes tests covering:

- Camera capture.
- Color detection.
- Object detection.
- Dominant color recognition.
- ArUco marker detection.

The weekly sections record the development and physical integration tests performed during the competition preparation. They do not imply that every scenario was validated.

---

## Requirements

### Hardware

- Raspberry Pi.
- Camera.
- Arduino.

### Software

- Raspberry Pi OS.
- Python.
- OpenCV.
- NumPy.
- PySerial.
- Git.

---

## Team

<p align="center">
  <strong>Vortex</strong><br>
  <em>Candidates 2026</em>
</p>
