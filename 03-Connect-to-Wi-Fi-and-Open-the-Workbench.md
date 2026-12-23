# 03 · Connect to Wi-Fi and Open the Workbench

[English guide](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/MOZI-DIY-Kit-Guide) · [简体中文](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/03-%E8%81%94%E7%BD%91%E4%B8%8E%E6%89%93%E5%BC%80%E5%B7%A5%E4%BD%9C%E5%8F%B0) · [Troubleshooting](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Troubleshooting) · [Documentation index](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Documentation-Index)

> The workbench and API do not require authentication. Use them only on a trusted, isolated network.

## Connect the board

1. Connect the board to the computer with the USB data cable. Select the USB device in Arduino App Lab.
2. Use the Wi-Fi icon at the bottom right or the **Network Connection** dialog to configure Wi-Fi. You can skip the update prompt when using the official image.

![Connecting the board](https://raw.githubusercontent.com/ZhibanpandaRobot/mozi_runtime/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/media/mozi_ImageFlash_05.JPG)

![Configuring Wi-Fi](https://raw.githubusercontent.com/ZhibanpandaRobot/mozi_runtime/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/media/mozi_ImageFlash_06.JPG)

## Enable automatic startup and open the workbench

1. Open **Apps**, find `mozi` and check **Run at startup** in the tile menu.
2. Open the app editor and click **Run** at the top right. Wait for the app to start.
3. Click the Wi-Fi icon to find the board address. On a device on the same subnet, open `http://<board-IP>:1024` using the actual IP address.

![Checking startup settings](https://raw.githubusercontent.com/ZhibanpandaRobot/mozi_runtime/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/media/mozi_ImageFlash_07.JPG)

![Finding the board address](https://raw.githubusercontent.com/ZhibanpandaRobot/mozi_runtime/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/media/mozi_ImageFlash_09.JPG)

Find **Centering and Zeroing** on the control page. You will use this panel to assign servo IDs.

![MOZI control page](https://raw.githubusercontent.com/ZhibanpandaRobot/mozi_runtime/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/media/mozi_ImageFlash_10.JPG)

## What if Wi-Fi keeps dropping out?

Wi-Fi power saving on the board can interrupt the calibration heartbeat. Support the body, disarm and exit calibration. From the **application root on the UNO Q**, run:

```bash
sudo bash sketch/support/wifi-powersave-off.sh
```

The script disables Wi-Fi power saving and reconnects Wi-Fi once. An SSH session over Wi-Fi may drop briefly. After reconnection, check that the workbench status keeps updating before entering calibration again. See [Hardware deployment](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/en/deployment.md).

**Sources:** [First use](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/en/theFirstUse.md) · [Runtime safety policy (Chinese)](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/zh/%E5%AE%89%E5%85%A8%E7%AD%96%E7%95%A5.md)

---

Previous: [Flash the System Image](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/02-Flash-the-System-Image) · Next: [Assign Servo IDs](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/04-Assign-Servo-IDs)
