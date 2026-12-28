# H9 OPS IS

**The APRS-IS (internet) edition of [H9 OPS](https://github.com/Deadly447/H9-OPS).**

H9 OPS IS is the same app as H9 OPS, plus [APRS-IS](https://www.aprs-is.net/): it
connects to the APRS-IS network over the internet, shows stations from around the
world (not just the ones your radio hears), uses an online map, and can beacon your
position to APRS-IS as well as over the radio.

It installs next to H9 OPS as a separate app (package
`io.github.deadly447.h9ops.is`, its own name and icon), so you can keep both and
switch between them.

## Which app do I want?

|                | **H9 OPS** | **H9 OPS IS** (this app) |
|----------------|------------|--------------------------|
| What it is     | The radio only | The radio **plus** APRS-IS |
| Internet       | **None** — no internet permission at all | **Yes** — for APRS-IS and the online map |
| Stations shown | Only what your radio hears (direct + digipeated) | Those **plus** everything from APRS-IS |
| Map            | Offline maps you load yourself | Online map, with offline maps too |
| Beacon         | Over the radio | Over the radio and/or to APRS-IS |
| Where to get it | [Deadly447/H9-OPS](https://github.com/Deadly447/H9-OPS) | **here** |

If you want a phone that never touches the internet (the grid-down use case H9 OPS
was built for), install **H9 OPS**, not this. If the internet is up and you want the
wider APRS picture, this is the one.

## Install

Both apps need **H9 OPS firmware P2.6 or P2.5** (or P2.4, P2.2, P2.1, P2) on the
radio — stock TD-H9 firmware has no Bluetooth KISS service, so no H9 OPS app can
connect to it. The firmware, the flasher, CHIRP and the setup guide all live in the
[main H9 OPS repo](https://github.com/Deadly447/H9-OPS#step-by-step-setup). Flash the
radio there first, then come back here for the app.

**With Obtainium (automatic updates, recommended).**
In Obtainium tap **Add App** and paste:

```
https://github.com/Deadly447/H9-OPS-IS
```

That's the whole setup — this repo only ever has H9 OPS IS, so there's no filter to
set. (For the no-internet H9 OPS, add `https://github.com/Deadly447/H9-OPS` instead.)

**Without Obtainium.**
Download the latest `H9-OPS-IS-x.y.z.apk` from the
[Releases](https://github.com/Deadly447/H9-OPS-IS/releases) page and allow the install
when Android asks. On first run, grant Bluetooth (and Location when it needs your
position), then turn on APRS-IS under **Settings → APRS-IS**.

## Privacy note

Unlike H9 OPS, this app **does** use the internet, by design: APRS-IS is a public
network, and positions you send to it can be looked up on public map sites such as
aprs.fi. There are still no analytics, no ads, no sign-in and no cloud account — the
only server it talks to is the APRS-IS server you choose (default `rotate.aprs2.net`)
and the online map tiles. If you don't want any of that, use H9 OPS.

## Source and development

H9 OPS IS is built from the same source as H9 OPS, as a build flavor, in the main
repo: **https://github.com/Deadly447/H9-OPS**. File issues and follow development
there. This repo carries the H9 OPS IS releases only.

## License

See the [main repo](https://github.com/Deadly447/H9-OPS#license).
