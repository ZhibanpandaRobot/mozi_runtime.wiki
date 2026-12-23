# 09 · Shutdown and Charging

[English guide](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/MOZI-DIY-Kit-Guide) · [简体中文](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/09-%E5%85%B3%E6%9C%BA%E4%B8%8E%E5%85%85%E7%94%B5) · [Troubleshooting](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Troubleshooting) · [Documentation index](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Documentation-Index)

## End the session

1. [Stop moving](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/08-First-Stand-and-Walk) or [stop playback](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Motion-Playback-and-Stopping). Support the body and press **Emergency Disarm** or `Esc`.
2. Shut down and release the latching switch. Before changing wiring, disconnect the battery and all USB cables.

## MOZI V3.0 charging and battery FAQ

### Which charger and cable should I use?

Read the charger label. The port you use must supply **12 V at 2 A or more (at least 24 W)**. Total wattage alone is not enough, especially on multiport chargers. The hardware guide recommends a manufacturer-approved PD charger. If using QC, confirm compatibility and the same output profile. Use a Type-C cable rated for the protocol and power.

Keep the robot off with the switch released. Plug the cable into **charging port 13** on the servo adapter, not the UNO Q USB-C port. Do not operate servos while charging. Charge in a dry, ventilated place away from flammable materials. Never leave charging unattended.

> Stop charging immediately and contact support if you notice unusual heat, odor, battery swelling or leakage.

### How do I know when charging is complete?

Check the `CHG` indicator beside the charging port, labeled `CHG1` in the hardware guide.

| Indicator | Meaning |
| --- | --- |
| One flash every 2 seconds | Charging. |
| Steady light | Fully charged. |
| Off or another unexpected pattern | Check the charger, cable and battery connection as described below. |

### What if the indicator stays off or flashes abnormally?

1. Check the selected charger port for the fast-charging protocol and `12 V / 2 A` output described above.
2. Check that the Type-C cable supports fast charging, is firmly seated at both ends and connects to adapter port 13.
3. Switch off and unplug the charger and all other USB cables. Check that the battery is connected correctly to `CN1`.
4. If a known compatible charger and cable do not resolve the issue, contact support. Report the indicator pattern and, if safe to measure, the battery voltage. Do not short any terminals or open the battery pack.

### How do I measure battery voltage with a multimeter?

> **Only measure if you are familiar with a multimeter and can safely reach the test points.** `CN1` remains live with the battery connected, even when switched off. Never bridge adjacent `BAT` and `GND` contacts with a probe. If access is difficult, use a suitable insulated measurement adapter or contact support. Do not force the probes into place.

![CN1 voltage test points: red probe on BAT and black probe on GND](https://raw.githubusercontent.com/wiki/ZhibanpandaRobot/mozi_runtime/assets/battery_voltage_test.webp)

1. Shut down and release the switch. Unplug the charger and all other USB cables. Leave the battery connected to `CN1`.
2. Select DC voltage (`V⎓`). On a manual-ranging meter, use `20 V` or another suitable range above `8.4 V`. Never use current, resistance or continuity mode.
3. Plug the black lead into `COM` and the red lead into `V` or `VΩ`, never a current jack.
4. Touch the black probe to the circled `GND` and the red probe to the circled `BAT`. Read the voltage. Remove the red probe first, then the black probe.

About `8.4 V` indicates a nearly full pack. `7.4 V` is the nominal voltage, not a fixed charge percentage. Voltage varies with load and charge level. Check the indicator as well.

The charging specifications, indicator patterns and diagram come from the MOZI V3.0 Charging and Battery Pack FAQ.

**Sources:** [Hardware deployment](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/en/deployment.md) · [V3.0 assembly and power-on guide (Chinese PDF)](https://github.com/ZhibanpandaRobot/mozi_hardware/blob/e9f4ae9e656307cf7b057fc1c0fb362fbca6c5a3/assemble/MOZI_%E7%A1%AC%E4%BB%B6_V3.0%E8%A3%85%E9%85%8D%E4%B8%8E%E4%B8%8A%E7%94%B5%E6%8C%87%E5%8D%97.pdf)

---

Previous: [First Stand and Walk](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/08-First-Stand-and-Walk) · Back to: [MOZI DIY Kit Guide](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/MOZI-DIY-Kit-Guide)
