# 08 · First Stand and Walk

[English guide](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/MOZI-DIY-Kit-Guide) · [简体中文](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/08-%E9%A6%96%E6%AC%A1%E7%AB%99%E7%AB%8B%E4%B8%8E%E8%A1%8C%E8%B5%B0) · [Troubleshooting](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Troubleshooting) · [Documentation index](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Documentation-Index)

> Support the body, keep the area clear and have an independent power cutoff within reach. The default walk-and-get-up policy attempts to recover after a fall. Recovery involves large movements. A fall does not stop the policy.

## Enter the neutral standing pose

1. Complete [calibration and direction tests](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/07-Sensor-and-Joint-Calibration). Confirm normal response and cable clearance during small movements.
2. Open **Overview**. Check for 19/19 servos, fresh IMU readings, both calibrations complete or loaded, and no `health_blockers`, `walk_blockers` or `play_blockers`.
3. Support the robot upright. In **Motion Control** → **ARM & POLICY**, press **① Neutral / Arm**. Wait for all 19 joints to settle into the neutral standing pose.

## Start the built-in gait

Select the built-in `walk` under **Walk policy** and press **② Start selected gait**. Hold `W/A/S/D/Q/E` or the on-screen controls to move forward, backward, sideways or turn. Limit speed with **Command scale**.

| Goal | Action |
| --- | --- |
| Stop moving | Release the keys or press **Stop moving** to zero velocity commands. |
| Pause the gait | Press **Hold current pose**. Return to neutral before walking again. |
| Release all servo torque | Support the body and press **Emergency Disarm** or `Esc`. Software disarm does not replace a hardware emergency stop. |

See [motion playback](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Motion-Playback-and-Stopping) for deployed motions. If torque cuts out unexpectedly, [check diagnostics](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Export-and-Analyze-Diagnostics).

**Sources:** [Hardware deployment](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/en/deployment.md) · [Runtime safety policy (Chinese)](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/zh/%E5%AE%89%E5%85%A8%E7%AD%96%E7%95%A5.md) · [V3.0 assembly and power-on guide (Chinese PDF)](https://github.com/ZhibanpandaRobot/mozi_hardware/blob/e9f4ae9e656307cf7b057fc1c0fb362fbca6c5a3/assemble/MOZI_%E7%A1%AC%E4%BB%B6_V3.0%E8%A3%85%E9%85%8D%E4%B8%8E%E4%B8%8A%E7%94%B5%E6%8C%87%E5%8D%97.pdf)

---

Previous: [Sensor and Joint Calibration](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/07-Sensor-and-Joint-Calibration) · Next: [Shutdown and Charging](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/09-Shutdown-and-Charging)
