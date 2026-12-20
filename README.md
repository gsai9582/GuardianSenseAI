# GuardianSense AI
LightHouse 2026 • Track 02 — Superpowers in Your Pocket

A foreground mobile-first safety circle prototype. A phone can detect two deliberate shakes, initiate an 8-second cancellation window, capture an optional one-time GPS position, and send an incident to Serverpod/PostgreSQL. A trusted guardian uses a private key to view and acknowledge incidents.

## Project contents and status
This is a source overlay plus a scaffold script for Serverpod 4. The official CLI generates protocol/client code and platform scaffolding. Generated files are intentionally not hand-written. SDKs were unavailable in the development environment, so Dart compilation, device testing, and cloud deployment are pending. Do not represent this as a deployed app.

## Run
1. Install official Serverpod App Studio from https://serverpod.dev/appstudio and complete its tool setup. Use Flutter 3.44.4+ and Serverpod 4 per the official participant guide.
2. From this folder run `powershell -ExecutionPolicy Bypass -File setup.ps1`. The script creates build/guardiansense with three generated packages, overlays custom source, installs dependencies, generates typed clients and migrations, and analyzes the code.
3. From build/guardiansense run `serverpod start`. Use M in the interactive terminal to apply migrations if prompted.
4. On a real Android device, use the Cloud HTTPS API URL with `flutter run --dart-define=SERVER_URL=...` from guardiansense_flutter. Test on a phone with motion sensors and GPS. Add iOS location purpose text before iOS builds.
5. Create a safety circle, copy its guardian key, and paste that into a second device or browser. Run practice. Acknowledge on the guardian device, then resolve on the owner device.

## Architecture
- Flutter + Riverpod, sensors_plus, geolocator.
- Serverpod typed endpoints and PostgreSQL for durable circles and incidents.
- Access keys are randomly generated and hashed in the database. Owner can rotate the guardian key. Keep keys private. Keys remain in memory; save the owner recovery key privately before leaving. Restore owner access by entering that key, which rotates the guardian key. Add secure storage before wider use.
- Incident updates sync via 3-second polling. Guidance is deterministic based on trigger and whether location is available. Optional Gnani Prisma speech-to-text integration accepts a user-selected short WAV clip, with explicit consent and manual review before an SOS countdown. Configure GNANI_API_KEY as a protected server environment variable. Audio is not stored by this application. This feature requires cloud verification; no automatic emergency dispatch.
- A practice alert never sends real GPS. Foreground motion only; GPS is shared only when explicitly enabled and SOS sends successfully. This is an experimental prototype, not a dependable emergency service.

## Deployment
Claim the free trial at https://serverpod.dev/to/lighthouse-console. From the generated root run `serverpod cloud launch`. Select the free trial and keep PostgreSQL enabled. Verify the generated web deployment and API links on a different device. Use `serverpod cloud deploy` for updates.
Commit the generated project and migrations to GitHub only after checking ignore rules and removing config/passwords.yaml, credentials, keys, and personal location data. Never commit user secrets or test alert keys.

## 3-minute demo
- 0:00–0:30: Explain that trusted contacts often have no actionable information when a person needs assistance.
- 0:30–1:15: Create or join a private circle on two devices. Enable shake detection, demonstrate the cancellation countdown and cancel.
- 1:15–2:15: Send a practice alert, watch it become visible on the guardian device, acknowledge and resolve.
- 2:15–3:00: Explain Serverpod/PostgreSQL persistence, limited permissions, and current prototype limitations. Show the actual cloud URL only once deployed.

## Verification checklist (pending)
- Generate client and migrations; analyze both Dart packages; run on a real phone.
- Confirm invalid keys cannot access events, wrong-circle IDs cannot change status, rotation revokes old access, and guardian cannot resolve or initiate alerts.
- Confirm practice does not contain coordinates, cancelling countdown creates no record, shake works only when armed, and absent location does not block an alert.
- Verify cloud site and public repository; submit https://tally.so/r/Dq1zMl only after they are valid.
