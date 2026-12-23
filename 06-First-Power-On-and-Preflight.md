# 06 · First Power-On and Preflight

[English guide](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/MOZI-DIY-Kit-Guide) · [简体中文](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/06-%E6%95%B4%E6%9C%BA%E9%A6%96%E6%AC%A1%E4%B8%8A%E7%94%B5%E4%B8%8E%E9%A2%84%E6%A3%80) · [Troubleshooting](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Troubleshooting) · [Documentation index](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Documentation-Index)

## Before connecting the battery

Use page 8 of the [V3.0 assembly and power-on guide (Chinese PDF)](https://github.com/ZhibanpandaRobot/mozi_hardware/blob/e9f4ae9e656307cf7b057fc1c0fb362fbca6c5a3/assemble/MOZI_%E7%A1%AC%E4%BB%B6_V3.0%E8%A3%85%E9%85%8D%E4%B8%8E%E4%B8%8A%E7%94%B5%E6%8C%87%E5%8D%97.pdf). Keep power off until every check passes.

- Both boards are firmly seated with no misalignment, bent pins or loose metal.
- Check all 19 IDs against the [five wiring chains](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/05-Assembly-and-Wiring). No connectors are loose or reversed, no wires are exposed, cables allow joint movement and optional devices use the correct ports.
- The matching battery pack is undamaged and correctly oriented. Both switch cable ends are secure, the button is released, and USB and charger cables are disconnected.
- Support the robot with both feet off the floor. Clear the surrounding area and keep an independent power cutoff within reach.

## Power the complete robot from the battery

1. With the button released, plug the battery pack into **port 2 (CN1)**.
2. Keep fingers clear of joints. Press and latch the button, check that `PWR1` lights up and wait for the controller to boot.
3. [Open the workbench](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/03-Connect-to-Wi-Fi-and-Open-the-Workbench). Keep torque off and open **Diagnostics**. Confirm **19/19** servos online, fresh IMU readings and a successful MCU preflight.

If the power light stays off or servos are missing, [troubleshoot](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Troubleshooting) first. If you notice an unusual smell, smoke, excessive heat or persistent abnormal noise, switch off immediately. Disconnect the battery if safe and do not repeatedly power on.

After preflight, calibrate and test small movements. Check servo response and cable clearance before standing or walking.

**Sources:** [V3.0 assembly and power-on guide (Chinese PDF)](https://github.com/ZhibanpandaRobot/mozi_hardware/blob/e9f4ae9e656307cf7b057fc1c0fb362fbca6c5a3/assemble/MOZI_%E7%A1%AC%E4%BB%B6_V3.0%E8%A3%85%E9%85%8D%E4%B8%8E%E4%B8%8A%E7%94%B5%E6%8C%87%E5%8D%97.pdf) · [Hardware deployment](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/en/deployment.md) · [Runtime safety policy (Chinese)](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/zh/%E5%AE%89%E5%85%A8%E7%AD%96%E7%95%A5.md)

---

Previous: [Assembly and Wiring](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/05-Assembly-and-Wiring) · Next: [Sensor and Joint Calibration](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/07-Sensor-and-Joint-Calibration)
