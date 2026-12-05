# ExamMonitor

**Free, open-source exam monitoring for computer classrooms.**
Uzbek documentation: [README.md](README.md) · Cloud deployment (Uzbek): [BULUT_DEPLOY.md](BULUT_DEPLOY.md)

ExamMonitor lets a teacher watch and manage student computers during a
computer-based exam or a lab class. It has two modes:

| Mode | Server | Teacher interface | Student client |
|------|--------|-------------------|----------------|
| **LAN** | The teacher's own PC (`teacher_server.py`) | Desktop window (Tkinter) | `student_client.py` |
| **Cloud** | A WebSocket relay (`cloud/server.py`), deployable on Render's free plan | Browser panel (`cloud/panel.html`) | `cloud_client/student_client.py` |

The student client runs on **Windows**. It can be packaged into a single
`.exe` with PyInstaller, so Python is not needed on student machines.

## Features

- **Live screens.** Student screens appear as thumbnails; click one to enlarge it.
- **Window and URL monitoring.** The client reports the active window, the program
  and, for common browsers, the address-bar URL. Windows or sites that are not on the
  allow list, or that match the block list, are highlighted with a sound alert.
- **Messages.** Send a pop-up message to selected students or to everyone.
- **Lock / unlock** student screens and set a desktop wallpaper.
- **Remote control** of one student PC with mouse and keyboard. While this is active,
  the student always sees a "your computer is being controlled" notice.
- **Screen sharing and microphone** from the teacher to students (LAN mode only).
- **Exam log.** Every event is written to a CSV file in `logs\` (opens in Excel). LAN mode only.
- **Auto-discovery.** In LAN mode the client finds the server by itself; no IP address
  needs to be typed.
- **Rooms.** In cloud mode each class uses its own room code, so classes do not mix.

## Quick start (LAN mode)

Requirements on the teacher PC: Python 3.10+ and Pillow
(`pip install pillow`; `pyaudio` is needed for the microphone feature).

1. Copy `config.example.ini` to `config.ini` and **change `token`**. The same
   `config.ini` must be used on the server and on student PCs.
2. Start the server: double-click `run_server.bat` (or run `py teacher_server.py`).
3. Allow the ports in Windows Firewall (Administrator PowerShell):
   ```powershell
   New-NetFirewallRule -DisplayName "ExamMonitor TCP"   -Direction Inbound -Protocol TCP -LocalPort 50200 -Action Allow
   New-NetFirewallRule -DisplayName "ExamMonitor UDP"   -Direction Inbound -Protocol UDP -LocalPort 50201 -Action Allow
   New-NetFirewallRule -DisplayName "ExamMonitor Audio" -Direction Inbound -Protocol TCP -LocalPort 50202 -Action Allow
   ```
4. Build the client once: run `build_client.bat` (needs `pip install pyinstaller pillow uiautomation`).
   The result is `dist\student_client.exe`.
5. On each student PC, put `student_client.exe`, `config.ini`, `install_client.bat`
   and `uninstall_client.bat` in one folder and run `install_client.bat`. It copies the
   files to `C:\ExamMonitor\`, enables start at login and starts the client.
   To remove it, run `uninstall_client.bat`.

## Quick start (cloud mode)

1. Deploy the `cloud/` relay on Render with the included `render.yaml`
   (New → Blueprint) and set the `EXAM_TOKEN` environment variable.
2. Open the Render URL in a browser, enter the token and a room code, and connect.
3. In `cloud_client/`, copy `config.example.ini` to `config.ini`, set `token`,
   `server = wss://<your-app>.onrender.com` and the same `room`, then build and install
   the client as in LAN mode.

The relay only forwards messages between teacher and students; it writes nothing to
disk. Render provides HTTPS/WSS, so cloud traffic is encrypted. On the free plan the
server sleeps after 15 minutes without traffic and needs about 30 seconds to wake up.

## Configuration

All settings are in `config.ini` (see `config.example.ini` for comments):

| Key | Meaning |
|-----|---------|
| `token` | Shared secret; clients with a different token are rejected |
| `port`, `discovery_port`, `audio_port` | TCP 50200, UDP 50201, TCP 50202 by default |
| `server` | `auto` for discovery, or a fixed IP address |
| `screenshot_interval`, `screenshot_width` | Screenshot frequency (seconds) and width (pixels) |
| `show_banner` | Show the "exam monitoring is active" banner on student screens |

## Responsible use

ExamMonitor is meant for **legitimate exam supervision on computers that the
institution owns, with students informed in advance**.

- Use it only in your own classrooms and tell students that monitoring is active.
  Turning on `show_banner` keeps a visible notice on every student screen.
- Remote control always shows a notice to the student.
- Locking is temporary and reversible; the software does not delete or change student files.

## Security notes and limitations

- **Change the default token.** It is the main protection against unknown devices.
- **LAN traffic is not encrypted.** Use LAN mode only on a trusted network. Do not expose
  it to the internet or port-forward it; use a VPN or the cloud mode for remote access.
- Locking is not a full kiosk mode: an advanced user can end the process from Task
  Manager. Use Windows Group Policy or kiosk mode for strict lockdown.
- Cloud mode does not yet include the microphone, screen sharing or the CSV log.
- For a mature, full-featured alternative, see [Veyon](https://veyon.io).

## Contributing

Issues and pull requests are welcome, in English or Uzbek.

## License

[MIT](LICENSE)
