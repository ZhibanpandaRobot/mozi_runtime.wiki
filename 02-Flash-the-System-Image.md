# 02 · Flash the System Image

[English guide](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/MOZI-DIY-Kit-Guide) · [简体中文](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/02-%E7%83%A7%E5%BD%95%E7%B3%BB%E7%BB%9F%E9%95%9C%E5%83%8F) · [Troubleshooting](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Troubleshooting) · [Documentation index](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Documentation-Index)

## Download the image and tools

Use the downloads under [Before Flashing](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/en/theFirstUse.md) for the Debian image, flashing tool and Arduino App Lab. Prepare a Windows x64 or Linux AMD64 computer, Python 3.10 or later, Arduino App Lab 0.12.0 or later, a jumper cap or 2.54 mm ribbon cable, and a USB-C data cable.

## Enter download mode

Disconnect USB and external power from the board. Bridge `GND` and `USB_BOOT` in the rightmost column of `JCTL` as shown. Connect the data cable to the computer to enter `EDL` mode.

![Jumper position for flashing](https://raw.githubusercontent.com/ZhibanpandaRobot/mozi_runtime/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/media/mozi_ImageFlash_01.JPG)

## Flash the image

- Windows: double-click `Start ImageFlash` in the tool directory.
- Linux: open a terminal in a graphical desktop session, change to the tool directory and run `python3 ./unoq_image_flash.py`.

Select the downloaded `.tar.zst` file and decide whether to erase user data. The Windows guide recommends erasing data for the first flash. When the device is detected, start flashing and confirm.

![Selecting the system image](https://raw.githubusercontent.com/ZhibanpandaRobot/mozi_runtime/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/media/mozi_ImageFlash_02.JPG)

Wait for the completion message. Power off the board and remove the jumper before booting normally.

![Flash complete](https://raw.githubusercontent.com/ZhibanpandaRobot/mozi_runtime/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/media/mozi_ImageFlash_04.JPG)

**Sources:** [First use](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/en/theFirstUse.md)

---

Previous: [Check the Kit and Prepare Printed Parts](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/01-Check-the-Kit-and-Prepare-Printed-Parts) · Next: [Connect to Wi-Fi and Open the Workbench](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/03-Connect-to-Wi-Fi-and-Open-the-Workbench)
