# Bacons Monitor Tools

Bacons Monitor Tools is a Windows system tray app for quickly adjusting hardware brightness and contrast on compatible monitors using DDC/CI.

## Downloads
Download either file from the [latest release](https://github.com/President-Bacon/BaconsMonitorTools/releases/latest):
- `BaconsMonitorTools.exe` — **Portable:** download and run. No installation needed.
- `BaconsMonitorTools-Setup.exe` — **Installer:** installs as an application.

## Features

### Monitor controls
- Adjust brightness and contrast directly from the Windows system tray.
- Control each compatible monitor independently or save and restore settings across multiple monitors with shared profiles.

### Profiles
- Save an individual monitor’s brightness and contrast and reapply them from the tray popup.
- Save a shared profile that captures each monitor’s own settings, then restore those settings together.
- Rename, edit, or delete profiles. A profile can leave brightness or contrast unchanged if you only want to adjust the brightness or contrast.

### Calibration and monitor customisation
- Optional first-time calibration to determine the range of brightness and contrast of your monitors and the ability to recalibrate monitors to detect its brightness and contrast ranges.
- Set custom minimum and maximum values when the monitor’s reported range doesn’t suit your setup or you want to enforce min/max thresholds.
- Custom monitor naming, hide displays you don’t want in the tray popup.
- Choose an icon per monitor or add your own PNG. Show or hide the monitor stand, or turn the monitor icon off entirely.

### App settings
- Switch between light and dark themes and choose a system tray icon.
- Choose whether the popup closes when it loses focus and whether profile shortcuts appear in it.
- Optionally start the app when you sign in to Windows.
- Open the project page or the latest published release on GitHub from the About window.

## Monitor compatibility
This uses DDC/CI to communicate with your monitor. If a display doesn’t appear in the main popup, open **Monitor settings** from the tray menu and check that DDC/CI is enabled or used in the monitor’s on-screen menu.
DDC/CI support can vary by monitor and input. Some monitors support it over both HDMI and DisplayPort, while others may support it on only one input. If your monitor isn’t responding over HDMI, try DisplayPort if available. If you’re using a dock or adapter, try connecting the monitor directly to your PC.

## Settings and profiles

By default, both the portable and installed versions save settings and profiles for the current Windows user in
`C:\Users\[USERNAME]\AppData\Local\BaconsMonitorTools\settings.xml`

Default and custom monitor icons are saved in
`C:\Users\[USERNAME]\AppData\Local\BaconsMonitorTools\MonitorIcons`

You can choose a different folder in **App settings**. The portable EXE runs without installation, but it does not save settings beside the EXE by default.

## Screenshots

### Main tray popup
![Bacons Monitor Tools main popup with brightness and contrast controls](Application%20home.png)

### Shared profile editor
![Editing brightness and contrast for multiple monitors in a shared profile](Edit%20shared%20profile.png)

### Monitor settings
![Monitor settings and calibration options](Monitor%20settings.png)

### System tray icon
![Bacons Monitor Tools icon in the Windows system tray](Tray%20Icon.png)
