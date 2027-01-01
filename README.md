<div align="center">

# Projection Controller

### A TECHJIKU engineering project

Windows utility for moving application windows to a projector or secondary display.

[![TECHJIKU](https://img.shields.io/badge/TECHJIKU-Organisation-111111?style=for-the-badge&logo=github)](https://github.com/Techjiku) [![Website](https://img.shields.io/badge/Website-techjiku.co.in-0A7B83?style=for-the-badge&logo=googlechrome&logoColor=white)](https://techjiku.co.in)

[Organisation](https://github.com/Techjiku) · [Website](https://techjiku.co.in) · [Instagram](https://instagram.com/techjiku) · [Contact](mailto:jikutech@gmail.com)

</div>

---

> **Organisation:** TECHJIKU — *Engineering ideas into practical technology.*  
> **Leadership:** [Jaishree45](https://github.com/Jaishree45) — Co-Founder & CTO (as listed on the leadership GitHub profile).  
> **Project note:** This repository documents project-specific implementation, setup and limitations. Refer to the sections below before building or deploying.

---

A lightweight Windows utility for moving the active desktop application to an external display and restoring it to its original position when the presentation is finished.

Projection Controller is designed for presenters, teachers, trainers, and anyone who regularly uses a projector or second monitor. It provides both a small always-on-top control dock and global keyboard shortcuts.

## Features

- Detects an available secondary display.
- Moves the active application window to the first non-primary display and maximises it.
- Remembers the original window position, dimensions, and state so it can be restored.
- Returns the previously projected application before projecting another one.
- Offers dock buttons and keyboard shortcuts.
- Works with many standard Windows desktop applications; protected or elevated windows may require matching permissions.

## Requirements

- Windows 10 or Windows 11.
- A connected second display, projector, or TV.
- Windows display mode set to **Extend**.
- AutoHotkey **v2** to run the source file.

> **Important:** This application moves a real application window. It does not create a separate presenter copy or mirror the desktop. Set Windows to Extend mode with `Win + P`.

## Run the application

### Run the included executable

1. Open the repository on your Windows computer.
2. Download `Projection_app.exe` from the repository.
3. Run the executable. The control dock should appear on the primary display.

Only run executables you trust. Windows SmartScreen may display a warning for an unsigned or unfamiliar application.

### Run from source

1. Install [AutoHotkey v2](https://www.autohotkey.com/).
2. Clone or download this repository.
3. Run `ProjectionController.ahk`.

AutoHotkey v1 is not compatible with this source.

## Usage

1. Connect the projector or second monitor.
2. Press `Win + P` and choose **Extend**.
3. Open the application you want to show and make it the active window.
4. Press `Ctrl + Alt + P` or click **SEND →** in the dock.
5. To restore the window, press `Ctrl + Alt + R` or click **RETURN ←**.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| `Ctrl + Alt + P` | Send the active application to the secondary display |
| `Ctrl + Alt + R` | Return the projected application to its saved position |
| `Ctrl + Alt + F` | Maximise the projected application |
| `Ctrl + Alt + S` | Stop projection and restore the application |

## How it works

The script uses AutoHotkey v2 window-management functions to identify the active window, read its current geometry and state, move it to the target monitor, and maximise it. The original geometry and state are stored so the application can be returned later.

The utility keeps one currently projected window. When another application is projected, the previously projected window is restored first.

## Troubleshooting

**No secondary display detected**
- Check the cable, adapter, and monitor power.
- Confirm that Windows lists both displays under **Settings → System → Display**.
- Select **Extend** using `Win + P`.

**The application does not move**
- Make the target application active before using the shortcut.
- If the target application runs as Administrator, try running Projection Controller with the same privilege level.
- Some protected or system windows cannot be repositioned by another application.

**A shortcut does not respond**
- Confirm the controller is running.
- Check for another application using the same key combination.
- Use the dock buttons as an alternative.

## Limitations

- The first non-primary display is selected as the projection target.
- Behaviour can vary for protected, elevated, or unusual full-screen applications.
- The tool moves windows; it does not manage projector hardware, duplicate audio, or provide a separate presenter view.

## Start with Windows (optional)

1. Press `Win + R`.
2. Enter `shell:startup`.
3. Add a shortcut to the executable in the Startup folder.

## Repository contents

```text
.
├── Images /                 # Project images
├── ProjectionController.ahk # AutoHotkey v2 source
├── Projection_app.exe       # Windows executable
└── README.md
```

## Contributing

Bug reports and improvements are welcome. Include your Windows version, display arrangement, target application, and steps to reproduce the issue.

## Licence

No licence is currently declared in this repository. Add a `LICENSE` file to specify reuse permissions.
