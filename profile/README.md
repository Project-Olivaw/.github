<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Project-Olivaw/.github/main/brand/olivaw-lockup-project-dark.png">
  <img src="https://raw.githubusercontent.com/Project-Olivaw/.github/main/brand/olivaw-lockup-project-light.png" alt="Project Olivaw" width="360">
</picture>

Project Olivaw is a robotics learning and building project by
[Juan Manuel Young Hoyos](https://github.com/Youngermaster): one person going from a Bluetooth car to
legged robots, drones and arms, one robot at a time. Firmware is Rust first (esp-hal and Embassy on
the ESP32 family), and so are the drivers, the SLAM and the telemetry hub. Every robot is designed in
code, simulated and documented (assembly manual, tutorial video, bill of materials) before it is
built, and each README says plainly what has been built and what has not.

## Robots

| Repository | What it is |
| --- | --- |
| [estel](https://github.com/Project-Olivaw/estel) | E.S.T.E.L. (formerly Péndulo), a two-wheel self-balancing robot on stepper motors: filters, PID and LQR derived, simulated and written in Rust |
| [Lazaro](https://github.com/Project-Olivaw/Lazaro) | Two servos, an IMU and an ESP32-S2: a robot that learned to stand back up by reinforcement learning, run in integer maths |
| [potro](https://github.com/Project-Olivaw/potro) | P.O.T.R.O. (formerly Jansen walker), a 3D printed four-leg Jansen-linkage walker that steps in diagonal pairs like a young horse: two TT motors, printed chains, ESP32 |
| [scarab](https://github.com/Project-Olivaw/scarab) | S.C.A.R.A.B. (working title), a 3D printed six-legged walker with no servos: one or two TT motors, gears and six printed linkages draw every step. Designed and simulated, not printed |
| [vigia](https://github.com/Project-Olivaw/vigia) | V.I.G.Í.A. (working title), a very small USB desk robot: one servo, one 0.96 inch display, an ESP32-S2. It nods when your programs have news, and runs the software of [buho](https://github.com/Project-Olivaw/buho). Designed and simulated, not printed |
| [zancudo](https://github.com/Project-Olivaw/zancudo) | Quadruped on twelve serial bus servos: leg kinematics, parametric gaits and a MuJoCo model, in Rust |
| [olivaw-rover](https://github.com/Project-Olivaw/olivaw-rover) | Four-wheel mapping rover: encoder and gyro odometry with an EKF, lidar and depth camera |
| [olivaw-drone](https://github.com/Project-Olivaw/olivaw-drone) | Palm-sized ESP32-S3 quadcopter as the bench for a flight controller written from scratch in Rust |
| [olivaw-minidrone](https://github.com/Project-Olivaw/olivaw-minidrone) | The XW_Z1 ESP32 mini drone solder kit: soldering manual, Rust firmware, bench app and phone app |
| [RX-Robo-Rider-Arm](https://github.com/Project-Olivaw/RX-Robo-Rider-Arm) | Two pairs of SO-100 arms: print files, an assembly manual, how servos move between arms, and the software. The first pair works since 2025; the second is sliced |
| [so100-tools](https://github.com/Project-Olivaw/so100-tools) | M.A.N.I.T.A.S. (working title), tools that an SO-100 arm changes by itself: a printed coupling without motors or magnets, seven tools and a rack. In progress: simulated, not printed |

## The Olivaw car platform

| Repository | What it is |
| --- | --- |
| [olivaw-fw](https://github.com/Project-Olivaw/olivaw-fw) | Car firmware: ESP32, two DC motors, Bluetooth LE control, battery telemetry, lidar and MQTT behind features |
| [olivaw-pilot](https://github.com/Project-Olivaw/olivaw-pilot) | Phone controller for the car over Bluetooth LE, with the E-stop |
| [olivaw-hub](https://github.com/Project-Olivaw/olivaw-hub) | Telemetry hub: MQTT broker, ingest, SLAM and a web API in one Rust binary |
| [olivaw-dashboard](https://github.com/Project-Olivaw/olivaw-dashboard) | Ops view: live map, battery and link health, commands, activity timeline |
| [olivaw-lidar](https://github.com/Project-Olivaw/olivaw-lidar) | Pure-Rust driver for SLAMTEC RPLIDAR scanners (C1 first) |
| [olivaw-slam](https://github.com/Project-Olivaw/olivaw-slam) | 2D lidar SLAM in pure Rust, no ROS 2 required |

## Workshop

| Repository | What it is |
| --- | --- |
| [dummy-13-lamp](https://github.com/Project-Olivaw/dummy-13-lamp) | A desk lamp from a 3D printed Dummy 13 figure and a GU10 LED: a first mains wiring guide with meter tests before the wall. Designed, not wired yet |

## Tools and notes

| Repository | What it is |
| --- | --- |
| [olivaw-voice](https://github.com/Project-Olivaw/olivaw-voice) | Sci-fi droid voice kit for every robot: mood generator, synth, passive buzzer and PAM8403 back ends, MP3 module driver, in Rust |
| [olivaw-eyes](https://github.com/Project-Olivaw/olivaw-eyes) | Animated OLED eyes for every robot: 20 expressions, blinks and idle life, telemetry and voice moods, an SSD1306 task that never blocks the robot, in Rust |
| [olivaw-cli](https://github.com/Project-Olivaw/olivaw-cli) | Vendored, editable Rust components for robotics that you own, not a dependency you fight |
| [website](https://github.com/Project-Olivaw/website) | The project's landing page |
| [P-Olivaw-Second-Brain](https://github.com/Project-Olivaw/P-Olivaw-Second-Brain) | The project's notes: decisions, hardware, modules and lessons learned |
| [LeRobot-Second-Brain](https://github.com/Project-Olivaw/LeRobot-Second-Brain) | Notes for an SO-ARM100 leader and follower pair with LeRobot |

Logo, colours and type: [brand](https://github.com/Project-Olivaw/.github/blob/main/brand/README.md).
