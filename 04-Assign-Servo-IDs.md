# 04 · Assign Servo IDs

[English guide](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/MOZI-DIY-Kit-Guide) · [简体中文](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/04-%E9%80%90%E4%B8%AA%E8%AE%BE%E7%BD%AE%E8%88%B5%E6%9C%BA%E7%BC%96%E5%8F%B7) · [Troubleshooting](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Troubleshooting) · [Documentation index](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Documentation-Index)

**Every factory servo starts at ID `1`. Connect only one at a time. Assign every ID before assembly.** Writing an ID changes the servo EEPROM.

## Repeat for each servo

> Verify the servo and destination before writing. The ID confirmation dialog pauses the page heartbeat. Leaving it open for more than 1.5 seconds can trigger a calibration timeout. If unsure, cancel and check rather than rushing to confirm. After a timeout, re-enter calibration and rescan the bus to check the current ID before writing again.

1. Switch off and disconnect the battery pack and all USB cables. Connect one servo to any servo bus port on the adapter. Servos use a separate supply. See the [V3.0 assembly and power-on guide (Chinese PDF)](https://github.com/ZhibanpandaRobot/mozi_hardware/blob/e9f4ae9e656307cf7b057fc1c0fb362fbca6c5a3/assemble/MOZI_%E7%A1%AC%E4%BB%B6_V3.0%E8%A3%85%E9%85%8D%E4%B8%8E%E4%B8%8A%E7%94%B5%E6%8C%87%E5%8D%97.pdf) and [Hardware deployment](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/en/deployment.md) for wiring and power requirements.
2. Restore power and open the workbench. Select **Centering and Zeroing** → **Release Torque Now** → **Enter Calibration**.
3. Click **Scan Bus**. Select the servo under **Current Servo ID** and choose its **Destination Joint** using the table below.
4. Click **Write ID** and confirm. Wait for the MCU acknowledgment, then rescan. Verify the new ID is online with torque off. Disconnect power before swapping servos.

![Servo bus ports](https://raw.githubusercontent.com/ZhibanpandaRobot/mozi_runtime/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/media/mozi_ServoConfig_03.JPG)

![Connecting one servo](https://raw.githubusercontent.com/ZhibanpandaRobot/mozi_runtime/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/media/mozi_ServoConfig_04.JPG)

![Selecting a joint and writing the ID](https://raw.githubusercontent.com/ZhibanpandaRobot/mozi_runtime/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/media/mozi_ServoConfig_05.JPG)

## Left and right are from the robot’s perspective

| Joint | Left ID | Right ID |
| --- | --- | --- |
| Hip pitch | 10 | 20 |
| Hip roll | 11 | 21 |
| Hip yaw | 12 | 22 |
| Knee | 13 | 23 |
| Ankle pitch | 14 | 24 |
| Ankle roll | 15 | 25 |
| Shoulder pitch | 30 | 40 |
| Shoulder roll | 31 | 41 |
| Elbow | 32 | 42 |

The head is ID `50`. Check all 19 assignments: 12 in the legs, six in the arms and one in the head. If the scan shows a duplicate, [resolve the ID conflict](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Troubleshooting) before writing.

**Sources:** [First use](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/en/theFirstUse.md) · [Hardware deployment](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/en/deployment.md) · [V3.0 assembly and power-on guide (Chinese PDF)](https://github.com/ZhibanpandaRobot/mozi_hardware/blob/e9f4ae9e656307cf7b057fc1c0fb362fbca6c5a3/assemble/MOZI_%E7%A1%AC%E4%BB%B6_V3.0%E8%A3%85%E9%85%8D%E4%B8%8E%E4%B8%8A%E7%94%B5%E6%8C%87%E5%8D%97.pdf)

---

Previous: [Connect to Wi-Fi and Open the Workbench](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/03-Connect-to-Wi-Fi-and-Open-the-Workbench) · Next: [Assembly and Wiring](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/05-Assembly-and-Wiring)
