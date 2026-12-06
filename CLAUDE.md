# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**VocalTouch Simulator** - A web-based prototype for a caregiver communication device. It simulates a physical assistive device (the "tablet") with 10 tactile keycaps that a patient presses to request assistance (water, restroom, medicine, etc.), and a caregiver phone app that receives these requests in real-time via MQTT.

### Architecture

```
vocaltouch/
├── link.js              # Shared MQTT communication layer (used by both pages)
├── tablet/index.html    # Device simulator - 10 tactile 3D keycaps, Bluetooth LED, demo HUD
├── phone/               # Caregiver app
│   ├── index.html       # Dashboard with pending/assisted requests, settings dialog
│   ├── script.js        # Phone app logic: key press handling, TTS, notifications
│   ├── styles.css       # Main dashboard styling
│   ├── audio-indicator.css  # Animated speaker visualization
│   ├── dashboard-settings.css  # Settings dialog, link/Bluetooth status
│   └── confirm-dialog.css    # Clear history confirmation dialog
```

### Communication Flow

- **Tablet → Phone**: Key press events (`key_press`) and Bluetooth state changes (`bluetooth`)
- **Both directions**: Retained state topics for online/offline detection
- **Transport**: MQTT over WSS via public broker (`broker.hivemq.com:8884`)
- **Pairing**: Shared room ID (default in `link.js`, override via `#room=xxx` or `?room=xxx`)

## Key Files

### `vocaltouch/link.js` - Shared Communication Layer
- `VocalTouchLink.create({role, onStatus, onPeerState, onEvent})` - Main entry point
- Roles: `'tablet'` or `'phone'`
- Handles MQTT connection, reconnection, will messages, retained state
- Topics: `events`, `tablet/state`, `phone/state` under namespace/room

### `vocaltouch/tablet/index.html` - Device Simulator (single-file)
- **State**: 10 keys with trilingual labels (English/Tagalog/Bikolano), night mode, error state, Bluetooth, volume
- **Rendering**: SVG-based 3D trapezoidal keycaps with tactile symbols, braille locator dots
- **Demo HUD** (top-right): Link status, demo controls panel (bottom-center)
- **Audio**: Web Audio API synthesis for key press cadences + Web Speech API for phrases
- **Master loop** (100ms): Key release after 1.5s, Bluetooth 5s auto-reconnect

### `vocaltouch/phone/script.js` - Caregiver App Logic
- **Dashboard**: Two tabs - Pending Dashboard / Assisted History
- **Key press handling**: `receiveKeyPress()` validates and queues requests
- **TTS**: Language-specific voice selection (no English fallback), volume control
- **Notifications**: Error/success banners, live link/Bluetooth status indicators
- **History**: Clear all with confirmation dialog

## Running the Project

### Local Development
No build step required - pure static files. Serve with any static server:

```bash
# From the vocaltouch/ directory
npx serve .
# or
python3 -m http.server 8000
```

Then open:
- Tablet: `http://localhost:8000/tablet/`
- Phone: `http://localhost:8000/phone/`

### GitHub Pages Deployment
Per README: deploy the `vocaltouch/` folder contents to repo root. Pages served at:
- `https://<user>.github.io/<repo>/tablet/`
- `https://<user>.github.io/<repo>/phone/`

Both require HTTPS (GitHub Pages provides this) and internet access for MQTT broker.

## Important Behaviors

- **Room ID**: Default `vt-2eb967285df1458b3b43` in `link.js`. Override with `#room=custom-id` (6-64 chars: alphanumeric, `-`, `_`)
- **Bluetooth**: Simulated (browsers can't access real BT). Tablet LED toggles state; phone shows status. Auto-reconnects after 5s.
- **Speech**: Uses device-installed voices only. No fallback. Phone shows warning if language voice missing.
- **MQTT**: Public broker (`broker.hivemq.com`). Not private - anyone with room ID can intercept. Fine for demos, not real patient data.
- **Key press events**: Not queued - if phone is offline when key pressed, it's lost.

## Keyboard Shortcuts (Tablet)
- `1`-`9`: Press keys 1-9
- `0`: Press key 10 (Emergency)

## Demo Controls (Tablet HUD)
- **Voice**: Cycle English → Tagalog → Bikolano
- **Night Mode**: Dim non-priority keys (Hick's Law)
- **Red Error State**: All keys red, error buzz on press
- **BT Speaker**: Toggle Bluetooth connection
- **Volume**: 0-100% slider
- **Test Press Key #6**: Triggers Medicine key

## Data Structures

### Key Definition (tablet)
```js
{
  id: 1-10,
  labelEnglish, labelTagalog, labelBikol,
  phraseEnglish, phraseTagalog, phraseBikol,
  wavFile: "01_water.wav",
  nightPriority: boolean
}
```

### Phone Request Object
```js
{
  key: number,
  label: string,
  message: string,
  language: 'english'|'filipino'|'bikolano',
  timestamp: number,
  notified: boolean
}
```

## CSS Architecture

Phone uses CSS custom properties in `styles.css`:
- `--bg`, `--panel`, `--panel2`, `--cyan`, `--blue`, `--green`, `--amber`, `--red`
- Responsive breakpoints: 560px, 375px, 620px height
- Dark theme throughout

Tablet styles are inline in `index.html` (single-file deployment).

## Adding New Features

When adding keycap vocabulary: update both `keys` array in tablet and ensure phone's `languageSettings` in `script.js` has matching locale/prefixes for TTS voice selection.

When modifying MQTT topics: update `CONFIG.namespace` in `link.js` and ensure both pages use same version.