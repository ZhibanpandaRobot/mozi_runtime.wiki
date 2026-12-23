# 05 · Assembly and Wiring

[English guide](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/MOZI-DIY-Kit-Guide) · [简体中文](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/05-%E8%A3%85%E9%85%8D%E4%B8%8E%E6%8E%A5%E7%BA%BF) · [Troubleshooting](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Troubleshooting) · [Documentation index](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Documentation-Index)

## Match the parts to the assembly manual

Confirm that [all servo IDs are assigned](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/04-Assign-Servo-IDs). Check the parts against the [MOZI v1.0 assembly manual (Chinese PDF)](https://github.com/ZhibanpandaRobot/mozi_hardware/blob/e9f4ae9e656307cf7b057fc1c0fb362fbca6c5a3/assemble/%E5%A2%A8%E5%AD%90%E6%9C%BA%E5%99%A8%E4%BA%BAv1.0_%E8%A3%85%E6%9C%BA%E6%8C%87%E5%AF%BC%E6%89%8B%E5%86%8C.pdf) and follow its illustrations to fit each servo to its joint. The [Hardware documentation](https://github.com/ZhibanpandaRobot/mozi_hardware/blob/e9f4ae9e656307cf7b057fc1c0fb362fbca6c5a3/docs/en/index.md) also links to the assembly video. The wiring table below applies only to the Arduino UNO Q with the MOZI V3.0 servo adapter.

> Releasing the switch does not isolate all power. Disconnect the battery, charging cable and every other USB cable before assembly or changing connections.

## Mechanical assembly questions

| Question | Answer |
| --- | --- |
| Which screws secure the servos? | Use `M2 × 6` screws. They are in the bag with the most screws. |
| Are unthreaded servo mounting holes normal? | Yes. The holes are not pre-threaded. You can still install the servos. |
| Will a tight fit damage the printed part? | Remove any remaining print supports from the hole or gap. Align the bearing or printed part and press it in slowly and evenly. Do not pry it into place. |
| How do I fit end support bracket 02 at the foot? | Seat the bearing first. Select the correct left or right bracket and slide it in from the side between the foot servo (ID 14 or 24) and the printed footplate. |
| Which screws should I use if the back cover is loose? | Use `M2 × 8` self-tapping screws. |
| How can I spot a reversed part? | Compare the robot with the illustrations in **Full Robot Inspection 01** and **Full Robot Inspection 02** in the MOZI v1.0 assembly manual linked above. |

## Install the boards and switch

1. Align all four header groups on the adapter with the controller sockets. Seat and secure the adapter without forcing it.
2. Mount the switch board with its solder joints clear of metal. Use the 15 cm two-wire cable from `SW` to **port 12**. Check that the button moves freely and leave it released.

## Wire the five servo chains

See figure 3 on page 5 of the [V3.0 assembly and power-on guide (Chinese PDF)](https://github.com/ZhibanpandaRobot/mozi_hardware/blob/e9f4ae9e656307cf7b057fc1c0fb362fbca6c5a3/assemble/MOZI_%E7%A1%AC%E4%BB%B6_V3.0%E8%A3%85%E9%85%8D%E4%B8%8E%E4%B8%8A%E7%94%B5%E6%8C%87%E5%8D%97.pdf). Start at the port in each row and connect the servos in order with 15 cm three-wire cables. Left and right refer to the robot’s sides. **Board port numbers are not servo IDs.**

| Body part | Board port | Servo ID sequence |
| --- | --- | --- |
| Right leg | 1 (CN5) | 20 → 21 → 22 → 23 → 24 → 25 |
| Left leg | 3 (CN6) | 10 → 11 → 12 → 13 → 14 → 15 |
| Right arm | 9 (CN2) | 40 → 41 → 42 |
| Head | 10 (CN4) | 50 |
| Left arm | 11 (CN3) | 30 → 31 → 32 |

Connect any supplied LED or ToF sensor as shown in section 2 of the guide. Secure excess cable, leave slack at moving joints and check for pinching under screws or covers. Keep power disconnected for the next checks.

**Sources:** [Hardware documentation](https://github.com/ZhibanpandaRobot/mozi_hardware/blob/e9f4ae9e656307cf7b057fc1c0fb362fbca6c5a3/docs/en/index.md) · [MOZI v1.0 assembly manual (Chinese PDF)](https://github.com/ZhibanpandaRobot/mozi_hardware/blob/e9f4ae9e656307cf7b057fc1c0fb362fbca6c5a3/assemble/%E5%A2%A8%E5%AD%90%E6%9C%BA%E5%99%A8%E4%BA%BAv1.0_%E8%A3%85%E6%9C%BA%E6%8C%87%E5%AF%BC%E6%89%8B%E5%86%8C.pdf) · [V3.0 assembly and power-on guide (Chinese PDF)](https://github.com/ZhibanpandaRobot/mozi_hardware/blob/e9f4ae9e656307cf7b057fc1c0fb362fbca6c5a3/assemble/MOZI_%E7%A1%AC%E4%BB%B6_V3.0%E8%A3%85%E9%85%8D%E4%B8%8E%E4%B8%8A%E7%94%B5%E6%8C%87%E5%8D%97.pdf)

---

Previous: [Assign Servo IDs](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/04-Assign-Servo-IDs) · Next: [First Power-On and Preflight](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/06-First-Power-On-and-Preflight)
