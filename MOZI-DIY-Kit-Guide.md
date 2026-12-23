# MOZI DIY Kit Guide

[简体中文](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Home) · [Troubleshooting](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Troubleshooting) · [Documentation index](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Documentation-Index)

Start with the [kit inventory and printed parts](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/01-Check-the-Kit-and-Prepare-Printed-Parts). **Assign all 19 servo IDs individually before fitting the servos to their joints.** After assembly, preflight and calibration, select the built-in walking policy in the workbench.

> Before wiring, switch off and disconnect the battery and all USB cables. Support the robot whenever its servos are powered and keep an independent power cutoff within reach. `Esc` releases torque but does not replace a hardware emergency stop.

## From unboxing to first use

| Step | Task | Check before moving on |
| --- | --- | --- |
| 01 | [Check the Kit and Prepare Printed Parts](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/01-Check-the-Kit-and-Prepare-Printed-Parts) | Check boards, servos, cables and printed parts. |
| 02 | [Flash the System Image](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/02-Flash-the-System-Image) | Finish flashing, power down and remove the jumper. |
| 03 | [Connect to Wi-Fi and Open the Workbench](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/03-Connect-to-Wi-Fi-and-Open-the-Workbench) | Open the control page from the same subnet. |
| 04 | [Assign Servo IDs](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/04-Assign-Servo-IDs) | Verify all 19 IDs, one servo at a time. |
| 05 | [Assembly and Wiring](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/05-Assembly-and-Wiring) | Fit each joint and wire the five chains with power disconnected. |
| 06 | [First Power-On and Preflight](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/06-First-Power-On-and-Preflight) | Keep both feet clear of the floor and check all 19 servos, IMU and MCU preflight. |
| 07 | [Sensor and Joint Calibration](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/07-Sensor-and-Joint-Calibration) | Calibrate the IMU, zero joints, read back gains and test directions. |
| 08 | [First Stand and Walk](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/08-First-Stand-and-Walk) | Enter neutral, start the built-in gait and stop moving. |
| 09 | [Shutdown and Charging](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/09-Shutdown-and-Charging) | Support the body, disarm, switch off and identify the charging port. |

## Operation and troubleshooting

- [Motion Playback and Stopping](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Motion-Playback-and-Stopping)
- [Troubleshooting](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Troubleshooting)
- [Export and Analyze Diagnostics](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Export-and-Analyze-Diagnostics)

## Advanced topics and references

- [Simulation and Reinforcement Learning](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Simulation-and-Reinforcement-Learning)
- [Policy Validation and Deployment](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Policy-Validation-and-Deployment)
- [Runtime Development](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Runtime-Development)
- [Documentation Index](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Documentation-Index)

**Sources:** [Hardware documentation](https://github.com/ZhibanpandaRobot/mozi_hardware/blob/e9f4ae9e656307cf7b057fc1c0fb362fbca6c5a3/docs/en/index.md) · [First use](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/en/theFirstUse.md) · [Hardware deployment](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/en/deployment.md) · [Runtime safety policy (Chinese)](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/zh/%E5%AE%89%E5%85%A8%E7%AD%96%E7%95%A5.md)
