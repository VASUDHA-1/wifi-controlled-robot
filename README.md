# wifi-controlled-robot
Wi-Fi Controlled Robot using ESP32, ESP32-CAM and L298N Motor Driver
# Wi-Fi Controlled Robot using ESP32 and ESP32-CAM

## Project Overview

The Wi-Fi Controlled Robot is an IoT-based embedded systems project designed to control a robotic vehicle wirelessly using Wi-Fi communication.

The project uses an ESP32 microcontroller for motor control and an ESP32-CAM module for live video monitoring. The L298N motor driver controls the movement of the DC motors.

## Key Features

- Wireless robot movement control.
- Forward, backward, left, right and stop operations.
- ESP32-based motor control.
- Live video streaming using ESP32-CAM.
- Wi-Fi communication using Adafruit IO.

## Hardware Components

| Component | Function |
|---|---|
| ESP32 | Main microcontroller |
| ESP32-CAM | Live video streaming |
| L298N Motor Driver | DC motor control |
| 2WD Robot Chassis | Mechanical structure |
| DC Motors | Robot movement |
| 12V Battery | Power supply |
| Wheels and Caster Wheels | Mobility and stability |

## Software and Tools

- Arduino IDE
- ESP32 Board Support Package
- Adafruit IO
- Embedded C/C++

## Working Principle

1. The ESP32 connects to a Wi-Fi network.
2. Movement commands are received through the Wi-Fi-based control interface.
3. The ESP32 processes the commands.
4. The L298N motor driver controls the DC motors according to the received commands.
5. The ESP32-CAM provides live video streaming for remote monitoring.

## My Contribution

- Worked on the hardware implementation of the robot.
- Gained practical experience with the L298N motor driver.
- Learned about ESP32-based wireless communication and embedded systems integration.

## Project Team

Team Size: 4 Members

Department of Electronics and Communication Engineering  
JNTUA College of Engineering (Autonomous), Pulivendula

## Repository Structure

```text
wifi-controlled-robot/
│
├── README.md
├── images/
├── documentation/
├── hardware/
└── code/
```

## Future Improvements

- Develop a mobile application for robot control.
- Improve the camera monitoring interface.
- Add obstacle detection.
- Implement autonomous navigation.

## Note

This repository documents the project architecture, hardware components and implementation overview. Verified source-code files will be added after review.

**Security:** Wi-Fi passwords and API keys must never be committed to this public repository.
