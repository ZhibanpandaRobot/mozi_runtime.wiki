# 01 · Check the Kit and Prepare Printed Parts

[English guide](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/MOZI-DIY-Kit-Guide) · [简体中文](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/01-%E6%B8%85%E7%82%B9%E5%A5%97%E4%BB%B6%E4%B8%8E%E5%87%86%E5%A4%87%E6%89%93%E5%8D%B0%E4%BB%B6) · [Troubleshooting](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Troubleshooting) · [Documentation index](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Documentation-Index)

## Unpack and check the parts

Use page 2 of the [V3.0 assembly and power-on guide (Chinese PDF)](https://github.com/ZhibanpandaRobot/mozi_hardware/blob/e9f4ae9e656307cf7b057fc1c0fb362fbca6c5a3/assemble/MOZI_%E7%A1%AC%E4%BB%B6_V3.0%E8%A3%85%E9%85%8D%E4%B8%8E%E4%B8%8A%E7%94%B5%E6%8C%87%E5%8D%97.pdf) for the Arduino UNO Q and MOZI V3.0 servo adapter. Check optional items only if supplied.

| Category | What to check |
| --- | --- |
| Controller and servos | Controller, adapter, 19 servos and 19 three-wire servo cables (15 cm each) |
| Power and switch | Matching battery pack, switch board, 15 cm two-wire cable, compatible charger and cable |
| Tools | Screwdriver, matching screws and cable ties |
| Optional devices | LED, ToF sensor and cables, if supplied |

Do not apply power if pins are bent, wiring is damaged or the battery is swollen or leaking. Contact support.

## Prepare the printed parts and zeroing fixture

Open the [Model directory](https://github.com/ZhibanpandaRobot/mozi_hardware/tree/e9f4ae9e656307cf7b057fc1c0fb362fbca6c5a3/model) and check quantities in the STL filenames. For example, `X2` means two copies. The [Printing guide (Chinese)](https://github.com/ZhibanpandaRobot/mozi_hardware/blob/e9f4ae9e656307cf7b057fc1c0fb362fbca6c5a3/model/%E6%89%93%E5%8D%B0%E6%8C%87%E5%8D%97.md) describes single-plate, single-material printing and two-plate printing with a different support material. For a smaller printer, arrange individual STL files and join the split fixture with `M2.5 × 6` screws.

### Printing the parts yourself

- **How much infill should I use?** The recommended infill is **40%**.
- **Should I split the zeroing fixture?** Print it in one piece if it fits your printer’s build volume. Otherwise, use the split version.

**Leave the servos uninstalled.** Flash the board first so you can assign IDs in the workbench.

**Sources:** [Hardware documentation](https://github.com/ZhibanpandaRobot/mozi_hardware/blob/e9f4ae9e656307cf7b057fc1c0fb362fbca6c5a3/docs/en/index.md) · [V3.0 assembly and power-on guide (Chinese PDF)](https://github.com/ZhibanpandaRobot/mozi_hardware/blob/e9f4ae9e656307cf7b057fc1c0fb362fbca6c5a3/assemble/MOZI_%E7%A1%AC%E4%BB%B6_V3.0%E8%A3%85%E9%85%8D%E4%B8%8E%E4%B8%8A%E7%94%B5%E6%8C%87%E5%8D%97.pdf) · [Printing guide (Chinese)](https://github.com/ZhibanpandaRobot/mozi_hardware/blob/e9f4ae9e656307cf7b057fc1c0fb362fbca6c5a3/model/%E6%89%93%E5%8D%B0%E6%8C%87%E5%8D%97.md)

---

Previous: [MOZI DIY Kit Guide](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/MOZI-DIY-Kit-Guide) · Next: [Flash the System Image](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/02-Flash-the-System-Image)
