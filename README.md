# Freddy Stream Studio — Stream Deck Plugin

**TESTING PREVIEW • Windows • Local-first • No subscription**

Control Freddy's six mixer channels from a Stream Deck key, dial or compatible virtual device. One local pairing connects the entire Stream Deck plugin to the running desktop mixer. No Freddy cloud account, tunnel, inbound port or telemetry is required.

![Example 15-key layout recipe](Stream-Deck-15-Key-Layout.png)

*Illustrated configuration recipe, not a photograph or native Stream Deck export. Hardware compatibility is pending real-user testing.*

## Testing downloads

- [Stream Deck plugin installer](Freddy-Stream-Studio-Stream-Deck-Testing.streamDeckPlugin?raw=1) (official Elgato CLI-packaged preview)
- [Complete device layout and graphics pack](Freddy-Stream-Deck-Layouts-Testing.zip?raw=1) (14 editable recipes and PNG graphics; not native exported profiles)
- [Complete plugin source](Freddy-Stream-Deck-Source-Testing.zip?raw=1) and [SHA-256 checksums](SHA256SUMS.txt)
- [Detailed verification report](TEST-REPORT.md)

The separate Rev106 Studio bridge update is currently being tested by the project maintainer, and is not included in the public Studio installer yet. This public plugin preview is for code review, layout planning and testers with the compatible companion build. Native Windows/Stream Deck operation has not yet been verified.

![Actual Studio Bridge settings in the testing build](Studio-Bridge-Testing.png)

*Actual desktop software UI from a controlled test environment, bridge disabled; no paired physical device or measured signal.*

## What the plugin can do

| Action | Behaviour |
|---|---|
| Volume Step | Raise or lower the chosen channel in 1–10 percentage-point steps |
| Volume Dial | Rotate to adjust the selected channel (bounded to 10 points per event); push to toggle mute |
| Toggle Mute | Toggle mute on an available writable channel |
| Stream Mix Toggle | Include or exclude a channel when the supported Freddy-owned stream route is active |
| Personal Mix Toggle | Include or exclude a channel when the supported Freddy-owned personal route is active |
| Select Monitor | Select the configured headphones or speakers output when Freddy confirms the change |
| Soundboard Slot | Request one of the 80 configured soundboard slots; unconfigured slots are unavailable |

Key titles and dial feedback reflect confirmed desktop state. Unsupported actions do not invent a success indication; the device shows unavailable or a temporary alert. Fast dial events while a command is in flight may be coalesced by the device or dropped by the plugin, avoiding an uncontrolled series of volume changes.

## Requirements

- Windows 10/11 x64 running the **Freddy Stream Studio Rev106 Stream Deck-enabled testing update** (separate from this plugin).
- Elgato Stream Deck software version **7.1 or newer**, with its bundled Node.js 24 plugin runtime. Install the official app from [Elgato downloads](https://www.elgato.com/downloads).
- A supported Elgato app-connected device, such as a Stream Deck keypad or encoder device. The action API is device-agnostic; physical device behaviour is not yet verified.
- Linux and macOS desktop integration are not included in this preview. The official Stream Deck desktop app supports Windows and macOS; Freddy's current bridge targets Windows. Stream Deck Studio running Companion is not supported.
- The headphones/speakers endpoints, owned routing and sound slots must already be configured inside Freddy; this plugin does not install audio drivers or make third-party endpoint changes.
- Note: software requirements may change; refer to [Elgato's official requirements](https://help.elgato.com/hc/en-us/articles/34512594204049-Elgato-Stream-Deck-Software-System-Requirements).

## Install and pair

1. Back up Freddy settings and Stream Deck profiles. Install the separate Rev106 Windows testing update through the Freddy Studio update flow.
2. Install the testing plugin with the official CLI-packaged file if provided in this release. Alternatively, from the repository source use the official CLI build/link procedure below; do not overwrite another plugin or copy loose files over an existing plugin directory.
3. Open Freddy. In its Stream Deck integration settings, explicitly enable the local bridge. No network listener is opened. Copy the fresh one-time code.
4. In Stream Deck, select your device, create a new profile and drag a Freddy action onto a key or supported dial. Select it to open the property inspector.
5. Set the channel, step (or slot/destination). Paste the code into the **Local pairing** field and select **Pair**. The field clears immediately. One active pairing is shared by all Freddy actions in this plugin process.
6. Start with a quiet off-air test, e.g. a single 1% step on a known playback channel. Confirm the mixer, button title and actual output agree. Test the mute, monitoring and stream routing individually. Do not test new routing live.
7. Select **Disconnect** or stop the desktop bridge when finished. If either app restarts or disconnects, generate a new code and pair explicitly; there is no background auto-reconnect.

## Device layouts

These are **configuration recipes**, not importable native `.streamDeckProfile` files. Each device page includes a readable PNG illustration and editable JSON with the action name/settings per row and column. No live device serial, personal path, pairing code or token is packaged. Use the physical device's actual grid where the suggested shape differs.

- [Mini 6](profiles/mini-6.png) — six mute controls.
- [Neo 8](profiles/neo-8.png) — six mutes and monitoring.
- [Original / MK.2 15 key](profiles/original-and-mk2-15.png) — voice, stream inclusion, monitors, a sound.
- [XL 32](profiles/stream-deck-xl-32.png) — mute, stream, personal, gain and monitor.
- [Plus 8 + four dials](profiles/stream-deck-plus-8-4-dials.png) — dials for Mic, Chat, Media, Game.
- [Plus XL 36 + six dials](profiles/stream-deck-plus-xl-36-6-dials.png) — all six mixer channels on dials.
- [Pedal 3](profiles/stream-deck-pedal-3.png) — hands-free Mic/Chat mute and a sound slot.
- Mobile/Virtual 6, 15, 32, 64, Galleon 100 SD 12, G-Keys 6, S-Keys 10: find layout recipes in [profiles/](profiles/).
- Other Elgato-connected devices can use available Keypad/Encoder actions. There is no universal guarantee for older firmware, unsupported device hosts or direct HID/Companion devices.

![Plus recipe](Stream-Deck-Plus-Layout.png)

Create native profiles in the official Stream Deck app: choose your actual device, set up a profile using the corresponding recipe, and export the profile from the app's profile preferences. Profiles are specific to the device/platform; the native app must validate exports. The recipes intentionally avoid imitating undocumented profile archives. See [Elgato profile instructions](https://docs.elgato.com/streamdeck/sdk/guides/profiles/) and [device comparison](https://www.elgato.com/ca/en/explorer/products/stream-deck/stream-deck-device-comparison/).

## Build from source

Install Node.js 24 and the official Stream Deck app for native testing.

```sh
npm ci --ignore-scripts
npm test
```

Copy the pinned production `node_modules` into `com.freddysoftware.streamstudio.sdPlugin/node_modules` (or run the provided PowerShell packaging script). The official packaging CLI is pinned to 1.10.8; see [Elgato distribution](https://docs.elgato.com/streamdeck/sdk/introduction/distribution/).

```powershell
.\scripts\Build-Plugin.ps1
```

Build produces a candidate for private testing; no Marketplace submission or signing is claimed. All configuration assets are local. MIT applies to Freddy's original code and graphics, not the vendor SDK or trademarks. Dependency licences are preserved in each npm package; see THIRD-PARTY.md.

## Test status and feedback

- Source syntax checked, action/request validation and in-memory mocked protocol suite verified, including malformed response, no automatic reconnection and device layout grid validation.
- UI is the actual HTML property inspector, while layout illustrations are schematic graphics. No physical Stream Deck screenshot or paired hardware demonstration from this environment.
- A native Windows Stream Deck host, hardware dial rotation/push, real desktop bridge and audio endpoints still need to be exercised together.
- If you report a bug, include Windows and Stream Deck versions, device model, Freddy integration revision, selected action and symptoms. **Do not submit pairing codes, credentials, personal paths, serials or recordings.**

Freddy Software: [Website](https://freddysoftware.com/) • [GitHub](https://github.com/softwarefreddy) • [Support on Ko-fi](https://ko-fi.com/freddyai)

Freddy is an independent project; not sponsored or endorsed by Elgato or Corsair. Stream Deck and related marks belong to their respective owners.
