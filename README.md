# USBCEE PD Analyzer — downloads

Releases of the USBCEE PD Analyzer desktop app, for recording and inspecting USB Power Delivery traffic, VBUS,
current and CC levels with the USBCEE PD Analyzer.

## Download

**macOS** (Intel and Apple Silicon, macOS 10.15 or later): [USBCEE-PD-Analyzer-mac.dmg](https://github.com/usbcee/pd-analyzer-releases/releases/latest/download/USBCEE-PD-Analyzer-mac.dmg)

Open the disk image and drag **USBCEE PD Analyzer** to Applications. The first time you open it, macOS may say it
cannot check the app: open **System Settings → Privacy & Security** and choose **Open Anyway**.

**Windows** (Windows 10 and 11, 64-bit): [USBCEE-PD-Analyzer-windows-x64-setup.exe](https://github.com/usbcee/pd-analyzer-releases/releases/latest/download/USBCEE-PD-Analyzer-windows-x64-setup.exe)

Run the installer; it needs no administrator password. If Windows says *Windows protected your PC*, choose
**More info**, then **Run anyway**. Windows 7 and 8 are not supported.

**Linux** (64-bit Intel/AMD):

- Ubuntu, Debian and similar: [USBCEE-PD-Analyzer-linux-amd64.deb](https://github.com/usbcee/pd-analyzer-releases/releases/latest/download/USBCEE-PD-Analyzer-linux-amd64.deb), then `sudo apt install ./USBCEE-PD-Analyzer-linux-amd64.deb`
- Any distribution: [USBCEE-PD-Analyzer-linux-x86_64.AppImage](https://github.com/usbcee/pd-analyzer-releases/releases/latest/download/USBCEE-PD-Analyzer-linux-x86_64.AppImage), then `chmod +x` it and run it

On Linux, allow access to the analyzer once with `sudo usermod -aG dialout $USER`, then log out and back in.

## User guide

[USBCEE PD Analyzer User Guide (PDF)](https://github.com/usbcee/pd-analyzer-releases/releases/latest/download/USBCEE-PD-Analyzer-User-Guide.pdf): installing, connecting the analyzer, recording, reading messages and power, arranging the window, saving and troubleshooting.

## Versions

All versions and their notes are on the [Releases](https://github.com/usbcee/pd-analyzer-releases/releases) page.
To update, download the newest version: on a Mac replace the app in Applications; on Windows and Linux install it
over the old one.

Support: support@usbcee.com
