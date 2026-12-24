# Remotely

Control your Mac or Windows computer from an iPhone or Android phone, on the same Wi-Fi or over the internet.

The computer runs a small Electron agent that streams its screen over WebRTC and applies mouse and keyboard input. The phone app pairs with it by scanning a QR code, shows the screen and turns touch gestures into input. One phone can watch every paired computer live at once, and several phones can control the same computer at the same time.

> **Status:** the Windows agent and the Wi-Fi and internet paths are tested end to end on Windows 11. The Mac `.dmg` and the phone apps build in CI but have not been run on real devices yet. Details, the audit and how to install on all four devices are in [HANDOFF.md](HANDOFF.md).

## Features

- Pair a phone by scanning a QR code; no account and no password
- Live screen with trackpad or direct-touch control, pinch to zoom, scrolling, right and middle click
- On-screen keyboard with a key bar (Esc, Tab, arrows, F-keys, sticky Ctrl, Alt, Shift and Cmd/Win)
- Multiple monitors, and clipboard sync in both directions
- All paired computers as live tiles on one screen; several phones on one computer at once
- Works on the same Wi-Fi with nothing else to run, or over the internet through a small signaling relay (with optional TURN)
- Signed signaling and end-to-end encrypted sessions: a relay can't forge messages or step into the session (see the security model)
- The agent stays in the system tray, can start at login, and keeps the computer awake while a phone is connected

## Tech stack

| Part | Built with |
|---|---|
| Desktop agent (`desktop/`) | Electron 45, `@nut-tree-fork/nut-js` for mouse and keyboard input, `getDisplayMedia` screen capture, `ws`, `qrcode`, electron-builder |
| Phone app (`mobile/`) | Expo SDK 58, React Native 0.88, React 19, TypeScript, `react-native-webrtc`, `expo-camera` (QR scan), `expo-clipboard`, `expo-secure-store` (pairing secrets) |
| Signaling relay (`server/`) | Node.js and `ws`, Docker-ready; mints short-lived TURN credentials |
| Transport | WebRTC: video over DTLS-SRTP, input over an SCTP data channel |
| CI | GitHub Actions builds the Windows `.exe`, Mac `.dmg`, Android `.apk` and an unsigned iPhone `.ipa` |

## How it works

```
 phone (mobile/)                         computer (desktop/)
 ┌──────────────┐   WebRTC: screen video  ┌──────────────────┐
 │ Expo / RN    │ ◀────────────────────── │ Electron agent   │
 │ controller   │ ──────────────────────▶ │ nut.js input     │
 └──────┬───────┘   data channel: input   └────────┬─────────┘
        │  signed signaling (offer/answer/ICE)     │
        ├──── ws://<lan-ip>:47800  (agent's built-in LAN relay)
        └──── wss://your-server    (server/, for internet access)
```

| Folder     | What                                                                 |
|------------|----------------------------------------------------------------------|
| `desktop/` | Electron agent for macOS + Windows. Shows a pairing QR code, streams the screen, applies mouse/keyboard input. |
| `mobile/`  | Expo (React Native) app for iOS + Android. Scans the QR, shows the screen, trackpad/touch gestures, keyboard. |
| `server/`  | Tiny Node signaling relay + TURN credential minting. Needed only for internet connections. |

## Security model

- Pairing = scanning a QR that contains the device ID and a 256-bit secret. The secret never leaves the two devices.
- Every signaling message is HMAC-SHA256 signed with that secret, timestamped, and nonce-checked. The relay
  (LAN or cloud) is untrusted: it can't read the secret, forge an offer, or swap DTLS fingerprints, so it can't
  man-in-the-middle the WebRTC session.
- Video and input travel over WebRTC (DTLS-SRTP / SCTP), end-to-end encrypted.
- "Unpair all phones" on the computer rotates the ID and secret.

## Run it

### 1. Desktop agent (Mac or Windows)

```bash
cd desktop
npm install
npm start
```

macOS: grant **Screen Recording** and **Accessibility** when prompted (buttons appear in the app), then restart it.
Windows: allow Remotely through the firewall on **private networks** so phones on your Wi-Fi can reach port 47800.

Build installers: `npm run dist:win` (on Windows) / `npm run dist:mac` (on a Mac).

### 2. Mobile app (iPhone / Android)

WebRTC needs native code, so Expo Go won't work. Use a development build instead:

```bash
cd mobile
npm install
npx expo run:android          # Android device/emulator (needs Android Studio)
npx expo run:ios --device     # iPhone (needs a Mac with Xcode)
# or build in the cloud, no Xcode/Android Studio required:
npx eas-cli@latest build --profile development --platform all
```

Then `npx expo start` and open the dev build.

Open the app → **Add computer** → scan the QR shown in the desktop agent. Tap the computer to connect.

### 3. Internet access (optional, for "from anywhere")

Same-Wi-Fi works with nothing else. For internet access deploy `server/` (any Node host or Docker: Fly.io,
Render, Railway, a VPS) behind HTTPS so it's reachable as `wss://…`. It answers `GET /health` for health checks.

```bash
cd server && npm install && PORT=8080 npm start
# or
docker build -t remotely-server server && docker run -p 8080:8080 remotely-server
```

Put the `wss://` URL into **Settings → Signaling server** on the computer, then re-scan the QR on the phone.

Most networks connect directly with STUN. Strict NATs / mobile carriers need a **TURN** relay (e.g. coturn,
or a hosted provider). Configure the server with:

| Env var | Meaning |
|---|---|
| `TURN_URLS` | `turn:turn.example.com:3478,turns:turn.example.com:5349` |
| `TURN_SECRET` | coturn `static-auth-secret` (short-lived creds are minted per connection) |
| `TURN_USERNAME` / `TURN_CREDENTIAL` | static creds instead of `TURN_SECRET` |
| `STUN_URLS` | override STUN (default: Google) |

## Using it on the phone

| Gesture | Trackpad mode (default) | Touch mode |
|---|---|---|
| 1-finger drag | move cursor | drag (mouse held) |
| tap | left click | click at that spot |
| 2-finger tap | right click | right click |
| 3-finger tap | middle click | middle click |
| long-press | start drag (click-and-hold) | right click |
| 2-finger drag | scroll | scroll |
| pinch | zoom in/out (cursor stays in view) | zoom in/out |

The toolbar at the top of a session has:
- **Keyboard:** opens the phone keyboard plus a key bar (Esc, Tab, Ctrl, Alt, Shift and Cmd/Win as sticky modifiers, arrows, F-keys).
- **Trackpad / Touch:** switches between the two modes in the table above.
- **Screens:** switches between monitors (shown when the computer has more than one).
- **Clipboard:** sends the phone clipboard to the computer, or fetches the computer's clipboard.
- **1×:** resets the zoom (shown while zoomed in).

**All computers at once:** with 2+ computers paired, tap **View all computers live** on the home screen. Every
computer streams as a live tile; tap one for full control, go back and the others are still connected.
Several phones (e.g. your iPhone and your Android) can be connected to the same computer at the same time.

The desktop agent keeps running in the system tray when its window is closed, can start at login, and keeps the
computer awake while a phone is connected.

## Tests

```bash
cd desktop
npm run test:e2e            # dev app: server + agent + two simulated phones at once
npm run test:e2e:packaged   # same against the built installer app in dist/
```

The end-to-end run starts the relay and an agent with a throwaway identity, then connects two simulated phones at once (one over the LAN relay, one over the internet relay). It checks the signed handshake, that a forged offer is rejected, that video frames arrive, that a click lands on the target pixel, the clipboard round trip, and that the first phone keeps working while the second connects. It moves your mouse and briefly uses the clipboard (restored afterwards).

Phone app checks: `cd mobile && npx tsc --noEmit && npx expo-doctor`.

## Project structure

```
desktop/
  src/main/        Electron main process: window and tray (main.js), input via nut.js (input.js),
                   built-in LAN relay (relay.js), settings and identity (config.js)
  src/renderer/    agent UI, screen capture and one WebRTC session per phone (app.js),
                   signed signaling (signaling.js, protocol.js)
  test/            end-to-end runner and a simulated phone controller
  scripts/         copies server/relay.js into the agent before start and build
mobile/
  App.tsx          navigation between the screens
  src/screens/     Home (paired computers), Scan (QR), Session (full control), All (live tiles)
  src/lib/         connection and signaling, paired devices, protocol, one session per computer
server/
  index.js         HTTP server, /health, ICE server list and TURN credentials
  relay.js         the signaling relay (the same code runs inside the desktop agent)
.github/workflows/build.yml   builds all four installers
HANDOFF.md         status, verification, install guide, audit notes
```

## Known limitations (v1)

- Not yet run on a real Mac or on real phones (see Status above). No code signing and no app store builds yet.

- No audio or file transfer yet.
- Windows: can't control UAC prompts or the lock screen (needs a Windows service).
- macOS: the login screen can't be controlled (Apple restriction for non-system apps).
- `react-native-webrtc` runs through RN's New Architecture interop layer (flagged by `expo-doctor`).

## Author

Sudheer Kumar Gupta · [GitHub](https://github.com/iamsrkg) · [Portfolio](https://iamsrkg.github.io/portfolio/) · [LinkedIn](https://www.linkedin.com/in/iamsrkg)
