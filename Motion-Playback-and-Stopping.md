# Motion Playback and Stopping

[English guide](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/MOZI-DIY-Kit-Guide) · [简体中文](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/%E5%8A%A8%E4%BD%9C%E6%92%AD%E6%94%BE%E4%B8%8E%E5%81%9C%E6%AD%A2) · [Troubleshooting](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Troubleshooting) · [Documentation index](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Documentation-Index)

## Play a deployed motion

1. Support the robot and keep a hardware power cutoff within reach. If you just uploaded with `--no-restart`, use **Hot reload policies** while disarmed.
2. Follow the [standing checks](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/08-First-Stand-and-Walk) and enter neutral. Confirm the stance is stable and the surrounding area is clear.
3. Open **Motion Control** → **POLICY PLAYBACK**. Choose a deployed policy under **Motion** and press **Start playback**. The robot transitions from its measured pose to the first frame.

## Stop, hold or disarm

A non-cyclic motion enters `HOLD` after the final frame and policy tail. Press **Stop & hold pose** to interrupt playback. Holding a pose is not the same as releasing torque.

- To return to standing, press **① Neutral / Arm**.
- To finish, support the body, press `Esc` to disarm and follow [shutdown and charging](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/09-Shutdown-and-Charging).
- For unexpected disarming, [check diagnostics](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Export-and-Analyze-Diagnostics).

**Sources:** [Hardware deployment](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/en/deployment.md) · [Runtime safety policy (Chinese)](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/zh/%E5%AE%89%E5%85%A8%E7%AD%96%E7%95%A5.md)
