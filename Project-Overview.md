# Overview
This project will develop a servo driver for the Raspberry Pi 4. The goal is to become familiar with process of developing motor drivers in embedded Linux and using them in user applications. Creating similar drivers for other sensors and actuators would be useful for robotics projects where abstracting away the low-level details of the hardware interaction in a driver would simplify development. 

![Hardware Layout Diagrams](images/servo_driver_diagram.png)

First, a test application will be developed to ensure the servo(s) can be controlled through their full range of motion. Next, a teleoperation application will be developed for manual servo control using a keyboard.

Notes for how to the PWM device was created in kernel space are available [here](https://github.com/cu-ecen-aeld/final-project-jackcenter/wiki/Rpi-PWM-Device)

# Target Build System
Buildroot

# Hardware Platform
Raspberry Pi 4 provided by the project team.

# Open Source Projects Used
The pigpio Library (https://abyz.me.uk/rpi/pigpio/)
Possibly some input device drivers.

# Previously Discussed Content
The Buildroot content will be relied on. Also, the driver code created in class will be used to guide driver development.

# New Content
GPIO driver development and automated hardware testing.

# Shared Material
N/A

# Source Code Organization
Buildroot at [final-project-jackcenter](https://github.com/cu-ecen-aeld/final-project-jackcenter)

The application code will be hosted in a repository at [final-project-application-servo-driver](https://github.com/jackcenter/final-project-application-servo-driver)

## Team project members:
Jack Center

# Links
[Project Page](https://github.com/users/jackcenter/projects/2)

# Future Work
- Add mutex for device data access
- Add configuration for servors to allow different ranges of motion