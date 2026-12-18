
<div align="center">

# αLPHA TEAM
# Object Detection Robot Car

### A Computer Vision–Based Autonomous Robot Car

**See the target. Recognize its color. Move toward it.**

<br>

![Project](https://img.shields.io/badge/Project-Robotics-14213D?style=for-the-badge)
![Computer Vision](https://img.shields.io/badge/Computer%20Vision-OpenCV-1F6FEB?style=for-the-badge)
![Camera](https://img.shields.io/badge/Camera-ESP32--CAM-0A9396?style=for-the-badge)
![Team](https://img.shields.io/badge/Team-αLPHA%20TEAM-6C63FF?style=for-the-badge)

</div>

---

## 📌 About The Project

**Object Detection Robot Car** is a computer vision and robotics project developed by **αLPHA TEAM**. The car uses an **ESP32-CAM** to capture visual information from its surroundings and a computer vision system to identify a target based on its color.

Once the target is recognized, the system determines where it is in the camera frame and uses that information to guide the car toward it.

The project brings together embedded systems, image processing, motor control, and a web-based interface in one integrated prototype.

## ✨ Key Features

The robot car offers **three operating modes**, each demonstrating a different computer vision or navigation capability:

- **Color Detection Mode:** Recognizes color targets, with support for seven different colors, and moves toward the selected target.
- **Black Line Following Mode:** Detects and follows a black line to navigate along a marked path.
- **Shape Recognition Mode:** Identifies shapes in the camera view.
- **ESP32-CAM Vision:** Captures visual information from the environment.
- **Computer Vision Processing:** Uses Python and OpenCV for image-processing tasks.
- **Web Interface:** Includes a website built with JavaScript and C# as part of the project system.
- **Hardware–Software Integration:** Combines camera input, processing, communication, and physical movement.

## ⚙️ Operating Modes

### 1. 🎨 Color Detection Mode

In this mode, the robot uses its camera and computer vision system to identify a target by its color. The system supports **seven colors** and uses the detected target's position to guide the car toward it.

### 2. 🛣️ Black Line Following Mode

In this mode, the robot detects a **black line** and follows its path. The line acts as a visual guide, allowing the car to navigate along a predefined route.

### 3. 🔷 Shape Recognition Mode

In this mode, the computer vision system analyzes the camera input to recognize shapes in the scene. This mode demonstrates the project's ability to identify visual patterns beyond color.

## 🔄 How It Works

The overall system follows a vision-to-decision workflow. The exact processing steps depend on the selected operating mode:

```text
             ┌─────────────────────┐
             │      ESP32-CAM      │
             │    Image Capture    │
             └──────────┬──────────┘
                        │
                        ▼
             ┌─────────────────────┐
             │  Python + OpenCV    │
             │  Image Processing   │
             └──────────┬──────────┘
                        │
                        ▼
             ┌─────────────────────┐
             │   Select Mode       │
             └──────────┬──────────┘
                        │
          ┌─────────────┼─────────────┐
          ▼             ▼             ▼
   ┌────────────┐ ┌────────────┐ ┌────────────┐
   │   Color    │ │ Black Line │ │   Shape    │
   │ Detection  │ │  Following │ │Recognition │
   └─────┬──────┘ └─────┬──────┘ └─────┬──────┘
         │              │              │
         └──────────────┼──────────────┘
                        ▼
             ┌─────────────────────┐
             │  Control Decision   │
             └──────────┬──────────┘
                        │
                        ▼
             ┌─────────────────────┐
             │  Motor Control      │
             └──────────┬──────────┘
                        │
                        ▼
             ┌─────────────────────┐
             │   Robot Car Action  │
             └─────────────────────┘
```

### Workflow Overview

1. **Capture:** The ESP32-CAM captures visual information from the environment.
2. **Process:** The computer vision application processes the camera input.
3. **Select Mode:** The system operates in one of its three modes: color detection, black line following, or shape recognition.
4. **Analyze:** The selected mode analyzes the visual input for its target feature.
5. **Decide:** The system uses the detection result to determine the required response.
6. **Act:** The control system operates the car's movement when required by the selected mode.

## 🧠 Computer Vision

Computer vision is the core of the project. Using **Python** and **OpenCV**, the system processes camera input for three different tasks:

- **Color Detection:** Finds and locates color-based targets.
- **Line Following:** Detects a black path to support route navigation.
- **Shape Recognition:** Identifies shapes in the captured scene.

Together, these modes demonstrate how one robotic platform can perform different vision-based tasks.

## 🔩 Hardware

The main hardware element confirmed for this project is:

| Component | Role |
|---|---|
| ESP32-CAM | Captures visual input from the environment |
| Robot Car Platform | Provides the physical mobile base |
| Motor Control System | Controls the car's movement |

*Additional component models and specifications can be documented here when the final hardware list is available.*

## 💻 Technologies Used

| Technology | Purpose |
|---|---|
| **Python** | Computer vision application |
| **OpenCV** | Image processing and color detection |
| **Arduino / Embedded C++** | Embedded control and hardware programming |
| **ESP32-CAM** | Camera input |
| **JavaScript** | Website functionality |
| **C#** | Website / application-side development |

## 🌐 Website Interface

The project also includes a web component developed using **JavaScript** and **C#**.

It forms part of the software side of the system and complements the computer vision and embedded-control components.

> Add a screenshot of the website here when available.

```md
![Website Interface](docs/images/website-interface.png)
```

## 📁 Project Structure

The repository contains the project presentation and compressed source-code packages. The internal folder structure may vary between the included packages.

A suggested structure for a clean source-code layout is:

```text
Object-Detection-Robot-Car/
│
├── Computer-Vision/
│   ├── detection/
│   └── requirements.txt
│
├── ESP32-CAM/
│   └── camera_firmware/
│
├── Robot-Control/
│   └── motor_control/
│
├── Website/
│   ├── frontend/
│   └── backend/
│
├── docs/
│   └── images/
│
└── README.md
```

## 🚀 Getting Started

The exact setup steps depend on the source package and hardware configuration used.

### Requirements

- ESP32-CAM module and the assembled robot car
- A computer capable of running the computer vision application
- Python environment
- OpenCV
- Arduino IDE / compatible embedded development environment
- The project's website dependencies and runtime

### Setup

1. Download or clone this repository.
2. Extract the source-code package you want to run.
3. Set up the ESP32-CAM and upload its firmware using the project's configured settings.
4. Install the Python dependencies required by the computer vision code.
5. Configure the camera connection details used by the application.
6. Run the computer vision application.
7. Start the website components according to their project configuration.
8. Test the target detection and car movement in a clear, controlled area.

*For exact commands, dependency versions, network settings, and upload instructions, refer to the relevant source files.*

## 🎯 Project Goals

- Apply computer vision to a real-world robotic system.
- Build a robot with three distinct modes: color detection, black line following, and shape recognition.
- Connect visual detection with physical movement and navigation.
- Combine embedded programming, software development, and robotics.
- Demonstrate how multiple technologies can work together in one project.

## 🔮 Future Improvements

- Improve detection stability under different lighting conditions.
- Enhance target localization and movement accuracy.
- Optimize the communication between software and hardware.
- Improve the website interface and system monitoring.
- Add more detailed performance testing and documentation.

## 👥 Team

<div align="center">

### αLPHA TEAM

**Designed, developed, and presented by αLPHA TEAM.**

</div>

## 🙏 Acknowledgements

Special thanks to the project supervisors and everyone who supported the team throughout the development process.

---

<div align="center">

</div>
