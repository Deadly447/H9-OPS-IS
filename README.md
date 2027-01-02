# H9 OPS IS

**The APRS-IS (internet) edition of [H9 OPS](https://github.com/Deadly447/H9-OPS).**

H9 OPS IS is H9 OPS plus [APRS-IS](https://www.aprs-is.net/): it connects to the
APRS-IS network over the internet, shows stations from well beyond what your radio
hears, uses an online map, and can beacon your position to APRS-IS as well as over
the radio. It installs next to H9 OPS as a separate app (package
`io.github.deadly447.h9ops.is`, its own name and icon), so you can keep both.

It needs the same H9 OPS firmware on the radio as H9 OPS does — stock TD-H9 firmware
has no Bluetooth KISS service, so the app can't connect to it. The steps below cover
everything from firmware to the app.

## Step-by-step setup

### 1. Download everything first

| What | Download | For |
|---|---|---|
| **H9 OPS firmware P2.6** *(tested on a radio)* | [`TD-H9-V1.0.38.P2.6.fw`](https://github.com/Deadly447/H9-OPS/raw/main/TD-H9-V1.0.38.P2.6.fw) | the radio |
| **Official TD-H9 firmware V1.0.38** | [`TD-H9-V1.0.38.fw`](https://github.com/Deadly447/H9-OPS/raw/main/TD-H9-V1.0.38.fw) | going back to stock, if you ever want to |
| **H9 OPS Desktop** | Windows: [`H9-OPS-Desktop.exe`](https://github.com/Deadly447/H9-OPS/releases/download/desktop-v0.7.0/H9-OPS-Desktop.exe) · Linux: [the H9 OPS repository as a ZIP](https://github.com/Deadly447/H9-OPS/archive/refs/heads/main.zip) | flashing the radio, programming it (Linux for now) and making offline maps |
| **CHIRP-next** | Windows: [chirpmyradio.com](https://chirpmyradio.com/projects/chirp/wiki/Download) · Linux: the newest `chirp-…-py3-none-any.whl` from the newest `next-…` folder at [archive.chirpmyradio.com/chirp_next](https://archive.chirpmyradio.com/chirp_next/) | programming channels and settings |
| **H9 OPS CHIRP driver** | Windows: [`tdh8.py`](https://github.com/Deadly447/H9-OPS/raw/main/chirp/tdh8.py) · Linux: in the repository ZIP above (`chirp/`) | CHIRP, with the P2 firmware settings |
| **H9 OPS PocketCHIRP driver** *(optional, beta)* | [`tdh9_p2_pocketchirp.py`](https://github.com/Deadly447/H9-OPS/raw/main/chirp/tdh9_p2_pocketchirp.py), plus PocketCHIRP and PocketCHIRP CHIRP Engine from Google Play | programming from an Android phone with PocketCHIRP (the app can also program the radio itself, ⋮ → Program radio…) |
| **H9 OPS IS app** | latest APK from [H9-OPS-IS releases](https://github.com/Deadly447/H9-OPS-IS/releases/latest), or with Obtainium (see [step 5](#5-install-the-app-on-android)) | the Android phone |
| **H9 OPS APRS decoder, beta** (optional) | [`APRS-1.0.15-D7beta1.bin`](https://github.com/Deadly447/H9-OPS/raw/main/APRS-1.0.15-D7beta1.bin) | the radio's separate APRS chip: a better packet decoder ([details](https://github.com/Deadly447/H9-OPS/blob/main/firmware/README.md#aprs-decoder-beta-aprs-chip)) |
| **Official APRS chip firmware 1.0.15** | [`APRS-1.0.15.bin`](https://github.com/Deadly447/H9-OPS/raw/main/APRS-1.0.15.bin) | going back to TIDRADIO's APRS decoder, if you ever want to |
| **H9 APRS Updater** (optional) | Windows: [`H9-APRS-Updater.bat`](https://github.com/Deadly447/H9-OPS/raw/main/tools/aprs-updater/H9-APRS-Updater.bat) and [`H9-APRS-Updater.ps1`](https://github.com/Deadly447/H9-OPS/raw/main/tools/aprs-updater/H9-APRS-Updater.ps1), in the same folder | updating the radio's separate APRS chip with TIDRADIO's `APRS-x.y.z.bin` |

> [!TIP]
> If a download opens in the browser instead of saving (common with `.py`, `.bin` and `.fw`
> files), **right-click the link → Save link as…** to save it straight to disk.

You also need a **USB-C data cable** (one that carries data, not just charge). On Windows, CHIRP
works most reliably with a **K1 programming cable** instead of the radio's USB-C port.

### 2. Install H9 OPS Desktop

**Windows:** nothing to install. Run `H9-OPS-Desktop.exe`. If Windows says *"Windows protected
your PC"*, click **More info → Run anyway** (the file isn't code-signed; its SHA-256 is on its
release). Flashing needs administrator: click **RESTART AS ADMINISTRATOR** on the Firmware tab
before you flash (making maps doesn't need it).

**Linux:** unzip the repository, open a terminal in its folder and run:

```bash
bash tools/h9flash/install.sh
```

It asks for your password (sudo) while it installs the USB rule; after that it runs without it.
Then open **H9 OPS Desktop** from the app menu.

### 3. Flash the radio

1. Charge the radio. Turn it **off** and plug the USB-C data cable straight into the computer
   (not through a hub).
2. In H9 OPS Desktop, open the **FIRMWARE** tab (on Windows, **RESTART AS ADMINISTRATOR** first).
   Hold **PTT + 3** while turning the radio on: it starts in update mode, and the tool
   finds it within a few seconds (**BR23 IN UPDATE MODE**). If Windows offers to
   format the radio's disk, click **Cancel**.
3. It loads your newest `.fw` download by itself. Check it shows
   `TD-H9-V1.0.38.P2.6.fw` with a green **checks OK** (or click it in **Recent downloads**, or
   **OPEN…**).
4. Click **UPDATE** and confirm. It backs up the whole radio to `h9-backups` in your home folder,
   writes the firmware (channels and settings are never touched), reads it all back, compares,
   and restarts the radio. Don't unplug it until the log says **update: done**.
5. On the radio, **Menu → Radio Info** should show `V1.0.38.P2.6`.

If anything goes wrong, just put the radio in update mode again and click UPDATE again: update
mode is built into the radio's chip, so it can always be retried. More in the main repo's
[firmware/README.md](https://github.com/Deadly447/H9-OPS/blob/main/firmware/README.md#flashing).

**APRS chip (optional).** The radio's APRS side is a separate chip with its own firmware
(*Menu → Radio Info → APRS Info*). To update it on Windows: radio off, hold **PTT + 7** while
turning it on, then use H9 OPS Desktop's **APRS CHIP** tab (pick the TD-H9's COM port, tick
PTT + 7, **UPDATE**), or [H9 APRS Updater](https://github.com/Deadly447/H9-OPS/tree/main/tools/aprs-updater).
On Linux the tab checks the `.bin` only, for now.

### 4. Program the radio: CHIRP and H9 OPS Desktop

**Windows:**

1. Install CHIRP-next.
2. Put `tdh8.py` somewhere you'll find it again, e.g. `C:\chirp-h9\tdh8.py`.
3. In CHIRP: **Help → Developer Mode**, restart CHIRP, then **File → Load Module** and choose
   `tdh8.py`. Do this each time you start CHIRP, before downloading from the radio.

**Linux:** in the repository folder, with the CHIRP wheel you downloaded:

```bash
bash chirp/install.sh ~/Downloads/chirp-…-py3-none-any.whl
```

It installs CHIRP with the driver and adds **CHIRP (TD-H9)** to the app menu. If it says it
added you to `dialout`, log out and back in once.

With CHIRP installed, H9 OPS Desktop's **PROGRAM** tab programs the radio too: **READ RADIO**,
change channels, radio settings or APRS settings, then **WRITE TO RADIO** (it backs up first and
checks what it wrote). Its **HELP** tab explains every setting. Use it or CHIRP, one at a time.
[How it works](https://github.com/Deadly447/H9-OPS/blob/main/tools/h9flash/README.md#program). It's Linux only for now; on Windows use CHIRP.

**Then:** radio on normally (not in update mode), connected by USB-C (or K1), and in CHIRP
**Radio → Download from radio**: the radio's port (`/dev/ttyACM0` on Linux, the COM port on
Windows), vendor **TIDRADIO**, model **TD-H9**. **Save the image** before you change anything.
The P2 firmware settings (Scan Speed, APRS Mute, SQ Tail, RX Filter, PTT Beep, MDC) are under
**Settings → P2 Firmware**. More in the main repo's
[chirp/README.md](https://github.com/Deadly447/H9-OPS/blob/main/chirp/README.md).

### 5. Install the app on Android

**With Obtainium (automatic updates, recommended).**

1. In Obtainium tap **Add App** and paste:

   ```
   https://github.com/Deadly447/H9-OPS-IS
   ```

2. Leave **Include prereleases** off. Tap **Add**, then **Install**.

This repo only ever has H9 OPS IS, so there's no filter to set. (Full notes in the main repo's
[docs/OBTAINIUM.md](https://github.com/Deadly447/H9-OPS/blob/main/docs/OBTAINIUM.md).)

**Without Obtainium.** Download the latest `H9-OPS-IS-x.y.z.apk` from
[Releases](https://github.com/Deadly447/H9-OPS-IS/releases/latest) on the phone, open it, and
allow the install when Android asks (it may ask you to allow installs from your browser or file
manager first).

Then:

1. Open the app and allow what it asks for (Bluetooth, to find the radio; location when it needs
   your position).
2. **⋮ → Choose radio**, pick the entry ending in **(BLE)**, and **Connect**. Don't pair the
   radio in Android's Bluetooth settings.
3. Turn on APRS-IS under **Settings → APRS-IS** (see [Using APRS-IS](#using-aprs-is)).

### 6. Make a map for your area

1. In H9 OPS Desktop, open the **MAPS** tab.
2. **Place:** type your coordinates (for example `37.87, -109.34`), paste a Google Maps or
   OpenStreetMap link, or click **PICK ON A MAP…**, and pick how many miles each way.
3. Tick the maps you want: **Street map** (roads, trails, places) and **Terrain** (hill shading
   and contours) are a good start; **USGS topo** and **Satellite** are US only. Click **ESTIMATE
   SIZES**, then **MAKE MAPS**.
4. Copy the files from the folder (**SHOW IN FOLDER**) to the phone, then in the app:
   **⋮ → Map file… → Choose the map file…** for the street map, and **Map file… → Terrain** for
   the terrain, topo or satellite file. More in the main repo's
   [MAPS.md](https://github.com/Deadly447/H9-OPS/blob/main/MAPS.md). (H9 OPS IS also has an online
   map, so an offline map is optional here.)

## Missing packets while charging

Charging the radio while it listens can make it miss packets, sometimes all of them. The app stays
connected and everything looks normal; the list just stops growing.

**Why:** chargers, cables and the battery's own charging circuit switch power on and off very fast, and
that can give off radio noise on the same frequencies the radio listens to. APRS signals are often weak, so
the noise buries them before they can be decoded. On one TD-H9 we measured, the background noise on the APRS
channel was about 20 dB higher (100 times the power) while charging, and no packets got through for more
than 30 minutes. It doesn't happen every time: the same radio has also received normally while charging.

This only affects what the radio hears. Stations from APRS-IS still arrive, so the list can look busy while the
radio hears nothing: check the ones marked RF. With the iGate on, packets the radio misses aren't passed on either.

**What to do:**

- Unplug the radio when you need APRS.
- Try another charger and cable, or a power bank.
- Keep the charger and cable away from the radio and its antenna. A clip-on ferrite on the cable may help.
- Or charge a spare battery away from the radio.

A few quiet minutes are normal where there isn't much traffic. If it stays quiet, unplug the charger first.

## Using APRS-IS

Everything APRS-IS is **off until you turn it on** under **Settings → APRS-IS**:

- **Receiving:** stations, weather, objects and messages from APRS-IS, on the same lists and map
  as the radio's, each marked APRS-IS or RF. Pick your region's servers, or your own. A
  range of 1–500 km around your position, up to 2000 stations, plus your own filter.
- **Sending:** beacon your position over the radio, to APRS-IS, or both — by hand or
  automatically (fixed interval or SmartBeaconing). With a passcode and "Keep my messages off the
  internet" off, it also acks messages from APRS-IS.
- **iGate:** pass on what your radio hears to APRS-IS, with your callsign as the iGate. Receive-only, so
  it's most useful where no other iGate hears your area; where others do, leave it off. It publishes
  other people's packets (NOGATE ones are held back). The Log marks each packet IGATED, HELD or MISSED.
  Your callsign shows on sites like aprs.fi only when your copy arrives first.
- An **online map** (OpenStreetMap and others) as the main map, with offline maps underneath.

## Privacy note

Unlike H9 OPS, this app **does** use the internet, by design: APRS-IS is a public network, and a
position you send to it can be looked up on public map sites such as aprs.fi. There are still no
analytics, no ads, no sign-in and no cloud account — the only servers it talks to are the APRS-IS
server you choose and the online map tiles. If you want a phone that never touches the internet,
install [H9 OPS](https://github.com/Deadly447/H9-OPS) instead.

## Source and development

H9 OPS IS is built from the same source as H9 OPS, as a build flavor, in the main repo:
**https://github.com/Deadly447/H9-OPS**. File issues and follow development there. This repo
carries the H9 OPS IS releases and its [roadmap](ROADMAP.md).

## License

See the [main repo](https://github.com/Deadly447/H9-OPS#license).
