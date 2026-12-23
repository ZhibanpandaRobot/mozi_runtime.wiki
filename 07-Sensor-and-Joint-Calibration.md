# 07 · Sensor and Joint Calibration

[English guide](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/MOZI-DIY-Kit-Guide) · [简体中文](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/07-%E4%BC%A0%E6%84%9F%E5%99%A8%E4%B8%8E%E5%85%B3%E8%8A%82%E6%A0%A1%E5%87%86) · [Troubleshooting](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Troubleshooting) · [Documentation index](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Documentation-Index)

## 1. Calibrate the IMU

Keep torque off, support the body securely and open **Diagnostics**.

1. **Gyroscope:** After warm-up, secure the robot upright and start calibration. Keep it still for 1.5 seconds and wait for at least 90 samples and a success message.
2. **Accelerometer:** Start multi-orientation calibration. Support the robot upright, upside down, face down, face up, on each side and at two or more oblique angles. Capture each orientation once still and wait 1.5 seconds.
3. **Solve and save:** Use at least eight orientations separated by at least 20°. Each sensor axis must reach both ≤ −0.5 g and ≥ +0.5 g. Check that the magnitude fit RMS residual is at most 0.01 g. If fitting fails, follow the prompts to add samples or undo the last one.
4. Check that both states in `/api/status` are `complete` or `loaded`. When upright and still, acceleration should be about `(0, −1, 0)` g, corrected angular rates near zero and projected gravity about `(0, 0, −1)`.

## 2. Zero each joint

> Support the body and keep the calibration page in the foreground. Avoid locking the screen or switching apps. A calibration heartbeat timeout releases all joints. If torque drops unexpectedly, see [calibration heartbeat troubleshooting](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Troubleshooting).

Select **Centering and Zeroing** → **Release Torque Now** → **Enter Calibration** → **Scan Bus**. Align the mechanical zeros shown below. If you do not have a fixture, position each joint by hand.

| Front | Side | Legs |
| --- | --- | --- |
| ![Front alignment](https://raw.githubusercontent.com/ZhibanpandaRobot/mozi_runtime/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/media/mozi_ServoCal_01.JPG) | ![Side alignment](https://raw.githubusercontent.com/ZhibanpandaRobot/mozi_runtime/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/media/mozi_ServoCal_02.JPG) | ![Leg alignment](https://raw.githubusercontent.com/ZhibanpandaRobot/mozi_runtime/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/media/mozi_ServoCal_03.JPG) |

Click **Set Zero** for each aligned joint. The servo will hold its neutral position. **Zero shoulder pitch with the arms hanging naturally.** The MCU applies the 45° forward offset.

![Setting joint zeros](https://raw.githubusercontent.com/ZhibanpandaRobot/mozi_runtime/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/media/mozi_ServoCal_04.JPG)

## 3. Set servo gains

In **Centering and Zeroing**, release torque, enter calibration and scan the bus again. Select the legs and arms separately under **Joint Group**. The first-use guide recommends `Kp` of `12` for legs and `8` for arms. `Kd` defaults to `0`. Write the settings for your robot and check both `EEPROM` and `RAM` readbacks.

![Setting gains by joint group](https://raw.githubusercontent.com/wiki/ZhibanpandaRobot/mozi_runtime/assets/calibration/servo-gains.png)

## 4. Check joint directions

In **Joint Direction**, test one joint at a time against the mapping table at the end of [Hardware deployment](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/en/deployment.md). If a direction is reversed, disarm before changing that row, then retest. Shoulder pitch direction is tied to the zero offset and cannot be changed on this page. Exit calibration and release torque when done.

**Sources:** [First use](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/en/theFirstUse.md) · [Hardware deployment](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/en/deployment.md)

---

Previous: [First Power-On and Preflight](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/06-First-Power-On-and-Preflight) · Next: [First Stand and Walk](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/08-First-Stand-and-Walk)
