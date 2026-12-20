# SleepDashboard

A simple bedside sleep dashboard web app.

## Features
- Dark, low-glare interface with a large clock
- Customizable ambient sleep sounds generated in the browser:
  - Brown noise
  - Fan-like noise
  - Low hum
- Volume control
- Scheduled wake time that automatically fades the sound out
- Settings saved in localStorage
- Single self-contained HTML file (no dependencies)

## How to host and use
1. Clone or download this repo.
2. On the host machine, serve the folder with any static web server, for example:
   ```bash
   python3 -m http.server 8080
   ```
3. On the laptop next to your bed, open `http://<host-ip>:8080` in a browser.
4. Tap the ☰ button to open controls, choose a sound, set volume and wake time, then press **Start Sleep Mode**.
5. The sound plays immediately and will fade out at the scheduled wake time.

Works best in fullscreen on a laptop or tablet kept next to the bed.
