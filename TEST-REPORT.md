# Testing report — 0.1.0.0

- Official Elgato CLI 1.10.8 packaging completed with no validation warnings after the marketplace icon and category fixes.
- Official SDK @elgato/streamdeck 3.0.9 installed with locked transitive dependencies. Node.js 24 syntax checks succeeded.
- In-memory mock of the line-oriented IPC bridge passed paired session, rejected-authentication, confirmed-state, malformed-response and explicit disconnect tests. Socket binding in the isolated environment was unavailable, so no real named-pipe transport or audio/hardware test is claimed.
- The manifest and every generated device layout were checked against the declared actions and grid size. Device diagrams are original layout illustrations, not native profile imports, screenshots of a real Stream Deck device, or photos.
- Inspector HTML and JS included, syntax checked. Actual native Stream Deck property inspector rendering must be tested; the cloud Chromium executable was unavailable. No user or customer data used.
- No cloud service, firewall change, shared account, or third-party login. No API credentials, private signing key, or user profile included.

## Native test checklist

Install the Rev106 testing desktop update and packaged plugin on Windows; select one device at a time; backup existing profiles, pair explicitly with a fresh code, confirm one quiet/off-air change, check readback on the key and in Freddy; verify disconnect and new-code requirements, unavailable/disabled route refusal, soundboard slots, profile changes, dial press and rotate. Record Windows/Stream Deck versions, device model, and exact action (without sensitive codes or personal info).

Then use the Elgato app's own export feature to create a native profile for the specific model. Do not mark a model as verified until it has been exercised.
