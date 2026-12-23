# Troubleshooting

[English guide](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/MOZI-DIY-Kit-Guide) · [简体中文](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98%E4%B8%8E%E6%95%85%E9%9A%9C%E6%8E%92%E6%9F%A5) · [Documentation index](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Documentation-Index)

> Switch off and disconnect the battery and all USB cables before rewiring. For unusual smells, smoke, excessive heat or persistent abnormal noise, switch off immediately, disconnect the battery if safe and do not repeatedly apply power.

## Printing and assembly

- [Infill and zeroing fixture](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/01-Check-the-Kit-and-Prepare-Printed-Parts): use 40% infill and print the fixture in one piece if it fits.
- [Servos, bearings, foot brackets and back cover](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/05-Assembly-and-Wiring): use `M2 × 6` screws for servos and `M2 × 8` self-tapping screws for the cover. Check for reversed parts against Full Robot Inspection 01 and 02 in the assembly manual.

## Flashing, networking and IDs

| Symptom | What to check |
| --- | --- |
| Flasher cannot detect the board | Follow [flashing](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/02-Flash-the-System-Image). With power off, check jumper placement. Use a USB-C data cable and confirm `EDL` mode. |
| Workbench does not open | Verify `mozi` is running. Check the [board address, subnet and port](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/03-Connect-to-Wi-Fi-and-Open-the-Workbench). The port is `1024`. |
| Duplicate ID or error `24` | Shared IDs block writes. Disconnect power and isolate one new servo before [assigning its ID](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/04-Assign-Servo-IDs). |
| Wrong ID written | Rescan during calibration. Select the misnumbered servo as the source and an unused destination joint. Write and rescan. |

## Why did the calibration heartbeat expire?

**Support the robot first.** In calibration mode, the board releases all joints and records `Calibration heartbeat expired` if it receives no calibration heartbeat for more than 1.5 seconds. Check page visibility first, then connectivity and status updates.

### The page stopped sending heartbeats

| Possible cause | What to do |
| --- | --- |
| Switching tabs or apps, minimizing the browser or locking the phone | A hidden page stops sending heartbeats. Some browsers may also treat a fully covered window as hidden. Keep the calibration page visible in the foreground. |
| Servo ID confirmation dialog left open for more than 1.5 seconds | The dialog blocks page scripts. Verify the ID beforehand and cancel if unsure. After a timeout, [rescan the bus](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/04-Assign-Servo-IDs) before repeating a write. |
| Frozen page, browser crash or computer sleep | Reopen the workbench after recovery. A normal close or refresh usually avoids this error because the calibration page tries to request disarm before it closes. |

### Network loss or stale status

- **Wi-Fi dropout:** A gap longer than 1.5 seconds can prevent heartbeats from reaching the board. For recurring dropouts, follow the [networking guide](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/03-Connect-to-Wi-Fi-and-Open-the-Workbench) to disable Wi-Fi power saving on the board.
- **The page opens but status stops updating:** After more than 1.5 seconds without a fresh status update, the page pauses calibration heartbeats. The board measures a separate 1.5-second timeout from the last heartbeat it received, then disarms if no new one arrives.

Once the page is visible, the network is stable and status updates resume, re-enter calibration and scan the bus. If disarming persists, [export diagnostics](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Export-and-Analyze-Diagnostics).

## Power, calibration and motion

| Symptom | What to check |
| --- | --- |
| `PWR1` stays dark or the board keeps rebooting | Switch off and check battery charge and connectors. If the light stays dark, check the switch cable at port 12 and follow section 4 of the hardware guide. |
| Servos in one limb do not move | Disconnect power and check the [board port, chain cables and IDs](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/05-Assembly-and-Wiring) in order. |
| Servo online but `joints_out_of_range` reported | On the [calibration page](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/07-Sensor-and-Joint-Calibration), align the mechanical zero and zero the joint, or use the centering function. Holding a joint outside encoder range is rejected with error `23`. |
| Reversed joint | Stop testing. Disconnect power, inspect wiring and placement, then repeat the [joint direction checks](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/07-Sensor-and-Joint-Calibration). |
| Walking cannot start | Check [Overview](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/08-First-Stand-and-Walk) for blockers. If you entered hold directly, return to neutral before walking. |
| Unexpected disarm | In **Diagnostics**, inspect `fault_details`, recent commands and MCU diagnostics. [Export data](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Export-and-Analyze-Diagnostics) if needed. |
| Charging light off or flashing abnormally | Check the 12 V / 2 A profile, cable, adapter port 13 and battery connection. See the [charging and battery FAQ](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/09-Shutdown-and-Charging) for indicator patterns and the voltage test diagram. |

**Sources:** [V3.0 assembly and power-on guide (Chinese PDF)](https://github.com/ZhibanpandaRobot/mozi_hardware/blob/e9f4ae9e656307cf7b057fc1c0fb362fbca6c5a3/assemble/MOZI_%E7%A1%AC%E4%BB%B6_V3.0%E8%A3%85%E9%85%8D%E4%B8%8E%E4%B8%8A%E7%94%B5%E6%8C%87%E5%8D%97.pdf) · [First use](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/en/theFirstUse.md) · [Hardware deployment](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/en/deployment.md) · [Runtime architecture](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/en/architecture.md)
