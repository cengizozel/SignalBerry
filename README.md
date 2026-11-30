# SignalBerry

<p align="center">
  <img src="screenshots/bb-ml.jpg" width="45%" alt="Message list (light mode)"/>
  &nbsp;&nbsp;
  <img src="screenshots/bb-chat.jpg" width="45%" alt="Chat (dark mode)"/>
</p>

SignalBerry is an Android 4.3 app that runs in the BlackBerry 10 Android runtime.
It connects to your own server: [signal-cli-rest-api](https://github.com/bbernhard/signal-cli-rest-api)
for Signal, plus the small [SignalBerry Bridge](https://github.com/cengizozel/SignalBerryBridge)
for message history.

## Inspiration

I got into digital minimalism as I was trying to get away from certain apps, and
privacy was a big part of it too. I look back at the time when phones like the
Nokia 3310 were the norm, and there's something serene about how disconnected they
were while still being perfect for keeping in touch. I wanted that feeling, just
with a physical keyboard and Signal. That ruled out Android and iOS. I know Apple
markets itself on privacy and iOS works great, but an iPhone is still always
online and can phone home whenever it wants.

I looked at the other options, but none of them lived up to the ideal I had in my
head. A [GrapheneOS](https://grapheneos.org) phone is a decent Android setup, but
it's still a smartphone and social media can be one tap away. Keyboard phones like
the [Unihertz Titan](https://www.unihertz.com) or the [Zinwa
Q25](https://zinwa.com), a modded BlackBerry Classic, run Android too. Dumbphones
like the [Light Phone](https://www.thelightphone.com) get rid of the distractions
but they can't run Signal. The [Punkt](https://www.punkt.ch) MP02 gets closer, but
it only has a nine-key keypad, it's a stripped-down Android underneath, and it
handles Signal through Pigeon, Punkt's own fork that trails behind the official
app. Then there's BlackBerry 10. It's not Android or iOS, the keyboard is amazing,
and BlackBerry shut down the BB10 servers in 2022, so there's nothing left for it
to phone home to. It's the perfect modern dumbphone, it just didn't have Signal.
[Instant](#how-it-compares-to-instant) exists, but it felt too slow, so I decided
to be the change I wanted to see in the world.

## How it compares to Instant

The only other practical way (as I started working on this) to use Signal on a
BlackBerry is [Instant](https://instant.waitberry.com). It reaches Signal through
a Matrix to Signal bridge, so your messages pass through a Matrix homeserver and a
bridge before they reach you, and some of that may run on infrastructure you don't
control. It's also closed source, and in daily use it lags and can take a while to
open a conversation. SignalBerry takes a narrower path. It talks to Signal through
signal-cli on your own server, with fewer hops and no Matrix layer in between.
It's open source, and it's built to open a chat **instantly** instead of after a
spinner. The trade-off is that SignalBerry only does Signal, while Instant bridges
many networks.

## How it works

You set up two things.

1. **The server**, from the [bridge repo](https://github.com/cengizozel/SignalBerryBridge).
   One `docker compose up` starts two services:
   - **signal-cli-rest-api**, the actual Signal client, linked to your account as
     a device
   - **SignalBerry Bridge**, which saves every message so the app can catch up
     later
2. **SignalBerry**, the app on your phone. It receives messages live over a
   WebSocket and sends them over the REST API.

signal-cli doesn't store anything, so a phone that was offline would miss
whatever happened while it was away. The bridge solves this by storing every
change, including edits, deletes, reactions, and read receipts, each with a
sequence number. On reconnect, the app requests every change after the last number
it received and applies each one once.

More detail in [docs/REDESIGN.md](docs/REDESIGN.md).

## Features

- Realtime messaging that catches up on anything missed while offline
- Sent, delivered, and read receipts, with tap to retry on failed sends
- Replies, reactions, and edits
- Delete for everyone
- Disappearing messages
- Group chats with mentions
- Photos and videos with an in-app viewer and player
- Voice notes with a waveform and speed control
- Search across chats and within a chat
- Built for the hardware keyboard, with Enter to send

## Setup

**1. Start the server** using the [bridge repo](https://github.com/cengizozel/SignalBerryBridge).

```bash
git clone https://github.com/cengizozel/SignalBerryBridge
cd SignalBerryBridge
echo "SIGNAL_NUMBER=+12223334444" > .env
docker compose up -d --build
```

**2. Link your Signal account.** Open this on the server and scan the QR code from
Signal on your phone, under Settings, Linked Devices.

```
http://YOUR_HOST:5000/v1/qrcodelink?device_name=signal-api
```

**3. Connect the app.** Install the APK from
[Releases](https://github.com/cengizozel/SignalBerry/releases) and fill in the
connect screen.

- Your Signal number, for example `+12223334444`
- signal-cli URL `YOUR_HOST:5000`
- Bridge URL `YOUR_HOST:9099`

That works on your home network with no token.

### Using it away from home

Port 5000 has no authentication, so only use it on a network you trust. To go
remote, expose the bundled auth proxy (port 5001) and the bridge instead, for
example through a Cloudflare Tunnel, then enter those public addresses in the app
and check the bridge token box. The full guide is in
[docs/REMOTE_ACCESS.md](https://github.com/cengizozel/SignalBerryBridge/blob/main/docs/REMOTE_ACCESS.md).

## Security and privacy

See [docs/SECURITY.md](docs/SECURITY.md) for the full details.

- **You host everything.** There's no SignalBerry account, no analytics, and no
  telemetry.
- **Token authentication.** When exposed to the internet, every request needs a
  shared token. The bridge and a bundled proxy in front of signal-cli-rest-api
  both verify it.
- **Modern TLS.** The BlackBerry runtime only supports TLS 1.0, so the app bundles
  [Conscrypt](https://github.com/google/conscrypt) to support TLS 1.3.
- **On-device hygiene.** Read receipts are off by default, `adb backup` is
  disabled, and logging out wipes all local data.

The token is shared, so this is single-user security, not per-device identity.
That's the right fit for a phone you own.

## Challenges worth documenting

- **Limited font.** The BlackBerry 10 font is missing newer emoji and many
  symbols, so UI icons either come from glyphs the device actually has or are
  drawn in code.
- **No VPN.** The runtime can't run Tailscale or WireGuard, so remote access goes
  through an outbound tunnel from the server.
- **No playback speed control before Android 6.** Voice notes use a custom player
  that speeds up without changing pitch.
- **Limited media decoding.** Some video, image, and audio formats won't play on
  the Q10, and the app shows a fallback where possible.

## Building

Plain Java with AppCompat, no Compose and no Material library, so it stays light
on the runtime. minSdk 18, target and compile SDK 36, built with the Gradle
wrapper and the Android SDK.

```bash
./gradlew :app:assembleDebug      # builds app/build/outputs/apk/debug/app-debug.apk
./gradlew :app:testDebugUnitTest  # runs the JVM unit tests
```

## Limitations

- "Delete for me" doesn't sync, since signal-cli doesn't support it. "Delete for
  everyone" works.
- Voice and video calls are not supported.
- Stickers are not rendered.
- The bridge stores its own copy of expired disappearing messages server side. The
  app honors expiry on device; bridge side expiry is a planned follow up.

## Credits

Built on [signal-cli](https://github.com/AsamK/signal-cli) by AsamK and the
[signal-cli-rest-api](https://github.com/bbernhard/signal-cli-rest-api) image by
bbernhard. Conscrypt by Google. Thanks to the BlackBerry community for keeping
these devices alive.
