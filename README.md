# Engineering projects

Robotics, embedded systems and energy projects by [Hithesh S Gowda](https://github.com/hitheshs20057-prog), Electrical and Electronics Engineering student in Bengaluru.

## Robotics and automation

### Humanoid and therapy robots

Companion robots for interactive learning and therapy. Research, development and proof of concept are complete for a few robots, and a hardware prototype is ready.

- Camera-based face and emotion recognition
- Voice interaction and servo-controlled movement
- **Built with:** Raspberry Pi 5, ESP32, Python, computer vision

### Autonomous warehouse robot simulation

A virtual warehouse for developing and testing mobile robots.

- 3D environment with storage racks, aisles, loading and unloading stations, packages and obstacles
- Mobile robot simulated in Gazebo
- **Next step:** SLAM, Nav2 and LiDAR-based obstacle avoidance
- **Status:** in progress
- **Built with:** ROS 2 Jazzy, Gazebo, URDF/Xacro, Python, C++, Ubuntu 24.04


### Six-axis robotic arm simulation

Simulated work cell for pick-and-place, with motion planning. In progress.

- **Built with:** ROS 2, MoveIt 2, RViz, Gazebo

### LiDAR SLAM mapping

Environment mapping with an RPLidar A8 and SLAM.

- **Built with:** RPLidar A8, ROS 2

### AXZOR factory simulation

Concept for a factory where a customer uploads a CAD file and robots handle material movement and machine tending.

- Factory layout with CNC and VMC work cells
- Raw-material storage, material handling, inspection and packaging zones
- Web dashboard with a CAD upload interface
- **Status:** in progress; the full workflow is not integrated end to end yet
- **Built with:** ROS 2, Gazebo, MoveIt 2, React, TypeScript, Three.js, Python, FastAPI


### Remote-controlled robo race vehicle

Four-wheel vehicle for track-based robo racing, with RC transmitter and receiver integration and motor and drivetrain assembly.

### Line follower robot

Mobile robot that follows a predefined path.

## Embedded systems and IoT

### Intelli Plug

Smart energy budgeting and phantom-load reduction. The work led to a research publication.

- **Built with:** PZEM-004T V4.0, embedded electronics

### ESP32-CAM shape detection

Live shape detection on a Wi-Fi camera stream, with a web dashboard.

- **Built with:** ESP32-CAM, Python, OpenCV, Flask

### IoT battery management system

Battery monitoring and management over IoT.

### Smart mirror

Smart mirror running on a Raspberry Pi 4B (4 GB).

### Garbage-collecting smart boat

Smart boat with camera-based features, using an ESP32-CAM.

### Forest fire detection with Telegram alerts

[Code and demo video](https://github.com/hitheshs20057-prog/forest-fire-detection)

Freelance project. A camera and sensor node watches a forest area and sends an alert to a Telegram chat when it detects fire. Shown working on a scale model.

- ESP32-CAM images are checked for fire through a live AI API
- Temperature, humidity and gas readings are reported to the same chat
- Alerts are sent through the Telegram Bot API over Wi-Fi
- **Built with:** ESP32-CAM, ESP32, temperature and humidity sensor, gas sensor, Arduino C++, Telegram Bot API

## Energy

- **Biogas generation using kitchen waste:** led to a research publication
- **Smart solar vegetable dryer:** solar-powered drying system
- **Greenhouse incubation system:** greenhouse monitoring and incubation
- **Piezoelectric energy harvesting:** energy generation for metro stations
