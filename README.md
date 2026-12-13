# COM2Keyboard

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Platform: Windows](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-lightgrey)
![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue)

English | [Türkçe](README.tr.md)

COM2Keyboard reads data from a serial (COM) barcode scanner and types it into the active window as keyboard input. It lets legacy RS-232 and USB-serial scanners work with any application that accepts text, without custom integration.

<p align="center">
  <img src="screenshots/02-connected-enter-active.png" alt="COM2Keyboard main window, connected, with received barcodes in the log" width="480">
</p>

## Features

- Lists available COM ports and selects the first one by default
- Configurable baud rate (default 9600; 8 data bits, no parity, 1 stop bit)
- Optional Enter key after each barcode
- Live log of received data
- Runs in the system tray; the tray icon shows the connection state (red: disconnected, green: connected)

## Requirements

- Windows 10 or 11
- Python 3.10 or later
- A barcode scanner that appears as a COM port

## Installation

```powershell
git clone https://github.com/taskhostw/com2keyboard.git
cd com2keyboard
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## Usage

```powershell
python COM2Keyboard.py
```

> The application interface is in Turkish. English equivalents are given in parentheses below.

1. Click **Port Tara** (Scan Ports) and choose the scanner's COM port.
2. Enter the baud rate if it differs from the default of 9600.
3. Click **Bağlan** (Connect).
4. Focus the window that should receive the input and scan a barcode.

The **Enter** button toggles the line ending:

| State | Behavior |
| --- | --- |
| `Enter: PASİF` (off, red) | Types the barcode only |
| `Enter: AKTİF` (on, green) | Types the barcode, then presses Enter |

### System tray

Closing the window with **X** or clicking **Sistem Tepsisine Al** (Send to Tray) hides the application to the system tray instead of exiting. Double-click the tray icon, or choose **Göster** (Show), to restore the window. Choose **Çıkış** (Exit) from the tray menu to quit.

## Building an executable

To build a single-file executable with [PyInstaller](https://pyinstaller.org):

```powershell
pip install pyinstaller
pyinstaller --onefile --noconsole --name COM2Keyboard --collect-all customtkinter COM2Keyboard.py
```

The result is written to `dist\COM2Keyboard.exe`. Unsigned executables that install keyboard hooks are sometimes flagged by antivirus software; if that happens, run the application from source.

## Troubleshooting

**The COM port is not listed.** Check that the scanner is connected and that Device Manager shows a COM port for it, then click **Port Tara** again.

**Data appears in the log but is not typed.** Make sure the target window has focus. If the target application runs as administrator, run COM2Keyboard as administrator too. Security software can also block keyboard hooks.

**The tray icon is missing.** Check the hidden icons menu in the taskbar, or restart the application.

## Dependencies

[pyserial](https://pypi.org/project/pyserial/), [keyboard](https://pypi.org/project/keyboard/), [customtkinter](https://pypi.org/project/customtkinter/), [pystray](https://pypi.org/project/pystray/) and [Pillow](https://pypi.org/project/pillow/).

## License

Released under the [MIT License](LICENSE).

## Author

**Behçet Akbulut**, AI operator and full-stack developer.

- Project page: [behcet.tr/en/projects/com2keyboard](https://behcet.tr/en/projects/com2keyboard)
- Website: [behcet.tr](https://behcet.tr)
- LinkedIn: [linkedin.com/in/behcet-akbulut](https://www.linkedin.com/in/behcet-akbulut)
- GitHub: [github.com/taskhostw](https://github.com/taskhostw)
