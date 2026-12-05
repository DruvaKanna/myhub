# Chat Chat

A code-based private messaging app. People exchange permanent five-character codes, confirm each other's current code, and then message privately from anywhere.

## Features

- Account registration and sign-in with bcrypt password hashing.
- Signed HttpOnly session cookies.
- Permanent random five-character connection codes.
- Two-way code confirmation before a connection is created.
- Private one-to-one text conversations and clickable website links.
- Private file attachments (up to five files per message, 15 MB per file by default).
- Private saved voice messages: record, preview, send, and play later, including when the recipient was offline.
- One-to-one live video calls between confirmed contacts using WebRTC and authenticated Socket.IO signaling.
- Incoming-call accept/decline, mute, camera toggle, and hang up.
- Blocking and reporting controls.
- Seven saved screen-color choices.
- Existing Tic-Tac-Toe feature.
- Existing SQLite conversations and attachments remain compatible; the voice-message feature uses the existing messages/files tables and does not require a destructive database migration.

## Run locally on Windows

1. Install Node.js 20 or newer.
2. Open Windows PowerShell.
3. Download the Chat Chat source ZIP for the `feature/voicemail-video-calls` branch:
   `https://github.com/DruvaKanna/myhub/archive/refs/heads/feature/voicemail-video-calls.zip`
4. Extract the ZIP and copy the repository-root Chat Chat files (`README.md`, `package.json`, `server.js`, `render.yaml`, `.env.example`, and the `public` folder) into a separate ChatChat folder. Do not copy other repository project folders.
5. Copy `.env.example` to `.env` and set a long random `SESSION_SECRET`.
6. Run `npm install`, then `npm start`.
7. Open `http://localhost:3000`.

Example PowerShell commands (run after downloading the ZIP to Downloads):

```powershell
$ErrorActionPreference = "Stop"
$downloads = Join-Path $HOME "Downloads"
$zip = Join-Path $downloads "ChatChat-voicemail-video.zip"
$extract = Join-Path $downloads "ChatChat-source"
$project = Join-Path $downloads "ChatChat"

Expand-Archive -LiteralPath $zip -DestinationPath $extract -Force
$source = Get-ChildItem $extract -Directory | Select-Object -First 1
New-Item -ItemType Directory -Force -Path $project | Out-Null

Copy-Item (Join-Path $source.FullName "README.md") $project
Copy-Item (Join-Path $source.FullName "package.json") $project
Copy-Item (Join-Path $source.FullName "server.js") $project
Copy-Item (Join-Path $source.FullName "render.yaml") $project
Copy-Item (Join-Path $source.FullName ".env.example") $project
Copy-Item (Join-Path $source.FullName "public") $project -Recurse -Force

Set-Location $project
Copy-Item .env.example .env
$secret = node -e "process.stdout.write(require('node:crypto').randomBytes(48).toString('hex'))"
(Get-Content .env -Raw).Replace("replace-this-with-a-long-random-secret-before-running",$secret) | Set-Content -Encoding ASCII .env
npm install
npm start
```

Open `http://localhost:3000`. Keep the PowerShell server window open. Press Ctrl+C to stop it; run `npm start` again to restart.

## Two-person connection test (correct direction)

1. Person A creates an account and shares Person A's own five-character code with Person B.
2. Person B creates a separate account and enters Person A's code in **Connect with a person**. Person B has now sent a request to Person A.
3. Person A opens **Requests**. Person A asks Person B to show Person B's current five-character code.
4. Person A enters **Person B's code** and chooses the contact name Person A wants to use for Person B, then selects Confirm.
5. The connection is now confirmed. Both people should see the conversation.
6. Send text in both directions and share a small supported file.
7. To test voicemails, Person A records, previews, and sends a voicemail. Sign Person B out or close Person B's browser before sending another voicemail; sign Person B back in and open the conversation. The saved recording should be available to play.
8. To test video calls, sign both people in at the same time in separate browser profiles. Person A starts a video call; Person B accepts. Test mute, camera off/on, and end call.

Use two different browser profiles (for example Chrome and Edge), not two tabs in the same profile, because tabs share the same sign-in cookie.

## Voicemails

The browser records audio using MediaRecorder. The recording is uploaded as a normal private conversation attachment and associated with a saved message. The recipient does not need to be online when the voicemail is sent. Audio playback uses an authenticated streaming endpoint that checks conversation membership and blocking status. Supported recording containers depend on the browser (WebM/Opus, MP4/M4A, or Ogg where supported).

Voice files are stored on the server alongside other attachments. This version is not end-to-end encrypted; the service operator may be able to access stored content.

## Video calls and operator configuration

Video calls use WebRTC for media and Socket.IO for authenticated signaling. Only currently connected, confirmed, unblocked contacts can invite each other. Calls are not stored as recordings. The app does not provide group calls.

- Local testing on `http://localhost:3000` can use the built-in public STUN setting.
- Production must use HTTPS. Browsers generally require a secure context before granting camera/microphone access; localhost is an allowed development exception.
- A TURN server is strongly recommended for reliable calls across restrictive NATs, firewalls, and mobile networks. The application supports these optional environment variables:
  - `TURN_URLS`: comma-separated TURN URLs, e.g. `turn:turn.example.net:3478?transport=udp,turns:turn.example.net:5349?transport=tcp`.
  - `TURN_USERNAME`: TURN username.
  - `TURN_CREDENTIAL`: TURN credential.
- Obtain these values from a TURN provider or your own correctly secured coturn deployment. Do not put real credentials in GitHub. The current simple environment-variable method supplies the TURN credential to authenticated browsers; use provider-issued short-lived credentials for a public service rather than a permanent shared secret.
- If TURN is not configured, some users/networks may be unable to connect even though the app and signaling server are running.

Video calls require camera and microphone permission from each participant. A user can decline a call, mute their microphone, disable their camera, or end the call. Only call people you know and trust.

## Environment variables

- `NODE_ENV`: `development` locally; `production` on the hosted service.
- `PORT`: HTTP port (default 3000).
- `SESSION_SECRET`: long random private signing secret; mandatory in production.
- `DATA_DIR`: persistent data directory (default `./data`).
- `MAX_UPLOAD_MB`: maximum size per uploaded file (default 15; capped at 25).
- `TURN_URLS`, `TURN_USERNAME`, `TURN_CREDENTIAL`: optional TURN relay configuration for video calls.

## Saved conversation compatibility / backups

The upgrade does not drop or rename the existing users, codes, connection_requests, connections, messages, files, blocks, reports, contact_names, preferences, or games tables. Existing SQLite database and upload folders must be copied into the new project's `data` folder before first start if you are upgrading an existing local installation. Back up the entire data directory and the old `.env` first. Keep the old `SESSION_SECRET` when preserving existing signed-in sessions; users can always sign in again if sessions expire or the secret changes.

For hosted deployments, use a persistent disk for both the SQLite database and uploaded files, and configure backups. The included Render Blueprint mounts persistent storage at `/var/data`.

## Security and production notes

- Passwords are hashed; sessions use signed HttpOnly cookies.
- Message, attachment, and audio endpoints check that the requester is a participant in the confirmed conversation.
- Socket.IO authenticates using the signed session cookie. Video-call signaling checks confirmed-contact status and only relays offers, answers, and ICE candidates between the two participants.
- WebRTC encrypts media in transit using its standard secure transport, but Chat Chat is not a security-audited product and does not provide a separate end-to-end encrypted messaging protocol.
- The five-character codes identify accounts for connection requests; they do not prove real-world identity. Share them only with people you know.
- Reports are stored but this version does not include an administrator review dashboard. Malware scanning, email verification, account recovery, monitoring, and a moderation workflow should be added before broad public deployment.
- Keep dependencies updated, use HTTPS, secure the TURN service, and never commit `.env`, database files, or uploaded content.

## Main files

- `server.js` — Express API, authentication, SQLite database, private uploads, Socket.IO, and call signaling.
- `public/index.html` — browser interface.
- `public/styles.css` — responsive interface and call/voicemail styling.
- `public/app.js` — browser behavior, MediaRecorder, WebRTC, and API integration.
- `render.yaml` — deployment blueprint.
