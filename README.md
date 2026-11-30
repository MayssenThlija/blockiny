# Blockiny

Blockiny is a Chrome extension for strict focus sessions. Choose the sites, choose the time, and start a session with no undo button.

![Blockiny setup](setup.jpg)

## Features

- Block custom websites for a fixed session.
- Optional focus goal shown on the blocked page.
- Pomodoro mode with focus rounds and breaks.
- Weekly schedule for automatic sessions.
- Optional YouTube allow-list for specific videos or playlists.
- Optional background sounds: white noise, brown noise, rain, and forest.
- Local stats for focused minutes, sessions, streak, and blocked attempts.
- Full-page view for easier setup and testing.
- Startup reminder: a "Time to focus?" notification when Chrome starts (if no session is running). Click it to open Blockiny.

## Screenshots

### Setup

![Blockiny setup screen](setup.jpg)

### Active session

![Blockiny active session screen](active.jpg)

### Blocked page

![Blockiny blocked page](blocked.jpg)

## Install locally

## Install locally

Requires Chrome 116 or newer.

1. Clone the repository (`git clone https://github.com/MayssenThlija/blockiny.git`) or download it as a ZIP and unzip it.
2. Open `chrome://extensions/` in Chrome.
3. Enable **Developer mode**.
4. Click **Load unpacked**.
5. Select the folder that contains `manifest.json`.

## Files

- `manifest.json`: extension config.
- `background.js`: session logic, schedules, alarms, notifications, and blocking rules.
- `popup.*`: setup and active-session UI.
- `blocked.*`: page shown when a blocked site is opened.
- `phase.js`: shared timing helpers.
- `yt-guard.js`: YouTube navigation guard for active sessions.
- `offscreen.*` and `noise.js`: optional focus sound playback.

## Privacy

This project stores data locally in the browser. Read `PRIVACY.md` for details.

## License

MIT. See `LICENSE`.
