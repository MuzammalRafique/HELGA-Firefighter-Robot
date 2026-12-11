# HELGA – Semi-Autonomous Fire Detection Robot

HELGA is a six-week collaborative robotics engineering project developed at IT:U. The team designed and assembled a mobile robot platform and integrated embedded sensing and motor control for basic navigation, obstacle avoidance, and fire-source detection.

> **Project scope:** HELGA is a prototype for fire detection and robotic assistance. The supplied project material does not demonstrate an operational fire-extinguishing mechanism, so this repository describes it as a fire-detection robot rather than claiming that it extinguishes fires.

## What the robot does

- Moves forward while monitoring its surroundings.
- Uses an ultrasonic sensor to detect obstacles.
- Changes direction toward the side with more available space when an obstacle is encountered.
- Uses a flame-detection sensor to identify a fire source; the final behaviour described by the project owner is to stop when the source is detected.

The daily project notes also document an earlier test behaviour in which the robot slowed down and scanned left and right after flame detection. The exact final control sequence should be confirmed against the demonstration and original source code.

## Main hardware documented

- Raspberry Pi 5 with Raspberry Pi OS
- Four-wheel drive robot chassis and geared DC motors
- Motor driver module (the scientific paper identifies an L298N; the daily notes also refer to a stepper-motor driver, so verify the exact installed driver against the assembled robot)
- Ultrasonic distance sensor (HC-SR04 documentation is included)
- Digital flame sensor module
- LED emitter / indicator and wiring
- Custom 3D-printed component mounts and chassis design files

See [`hardware/`](hardware/) for circuit diagrams, CAD/design files, photographs, pinout notes, and component references.

## Repository structure

```text
HELGA-Firefighter-Robot/
├── README.md
├── hardware/       # Circuit, chassis/design files, photos and component references
├── software/       # Software notes and separately labelled supplementary ROS 2 archive
└── documentation/ # Reports, research, presentations, planning files and demo video
```

## Development process

The project progressed through research and problem definition, concept development, prototyping, integration, and testing. The supplied archive contains daily reports, concept material, a scientific paper, poster, presentations, flow diagrams, project schedules, and a demonstration video.

## My contribution

My individual responsibilities included hardware assembly, soldering and electrical connections, writing the robot-control code, and testing/troubleshooting the integrated prototype. This was a collaborative team project, and the repository retains the wider project documentation.

## Testing and limitations

The project paper reports successful prototype integration, obstacle-avoidance tests, and flame detection within the sensor's effective range. It also notes minor deviations in straight-line motion and the need for sensor calibration and further testing. Results were obtained in controlled indoor conditions; they should not be interpreted as certification for real emergency-response use.

## Important note about the software archive

The original ZIP supplied for this repository did **not** contain the Python source file for the fire-detection/obstacle-avoidance controller. It did contain `software/helga_pick_and_place.zip`, a ROS 2 pick-and-place package using Nav2 and iRobot Create actions. That package appears to be a separate robotics exercise and is retained separately for completeness; it is **not** the HELGA fire-robot control code. Add the actual controller source under `software/` when available. No reconstructed code is presented as the original implementation.

## Further improvements

- Add and document the verified original robot-control source code.
- Record the exact motor-driver model, sensor model, GPIO pin mapping, and wiring.
- Improve motion consistency and sensor calibration.
- Expand repeatable obstacle and flame-detection tests.
- Consider safe remote monitoring and additional environmental sensing.

## Project information

- **Project:** HELGA – Firefighter Robot
- **Duration:** Six weeks
- **Institution:** IT:U, Austria
- **Platform:** Raspberry Pi 5
- **Languages / technologies:** Python, Raspberry Pi GPIO, embedded hardware, ultrasonic sensing, flame detection
