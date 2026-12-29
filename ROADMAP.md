# H9 OPS IS roadmap

Ideas, not promises: no dates, and the order can change. This page covers what
only H9 OPS IS has: APRS-IS, the online map and automatic beacons. The radio
side, the P2 firmware, H9 OPS Desktop and everything the two apps share are on
the [H9 OPS roadmap](https://github.com/Deadly447/H9-OPS/blob/main/ROADMAP.md).

Suggestions are welcome in the
[H9 OPS issues](https://github.com/Deadly447/H9-OPS/issues), where both apps are
developed.

## Still to do

### Security and reliability

- [ ] **Acks for APRS-IS messages over APRS-IS only.** Today they also go out
      over the radio, so with internet acks on, anyone on the internet can key
      your transmitter by messaging you. Messages an iGate put on the air will
      still be acked on the air. Until then, turning on "Keep my messages off
      the internet" stops these acks, and everything else you send to APRS-IS.

### Features

- [ ] **iGate: messages back to the radio.** Optional and off by default: carry
      internet messages to stations your radio heard directly in the last 30
      minutes, with a limit on how often it transmits. It makes the radio
      transmit by itself, so the receive-only iGate gets proven first.
- [ ] **Callsign lookup.** A station's licence details (name, class, grid,
      dates) from public databases, with what the app has heard of it.

### Ideas

- [ ] **KISS over the network.** Use a TNC on a PC or Pi instead of a radio over
      Bluetooth. It needs internet permission, so it would fit H9 OPS IS and not
      H9 OPS.

## Done

### APRS-IS

- [x] **The radio plus APRS-IS** (1.3.0): stations, weather and messages around
      you from APRS-IS, on the same map and lists as the radio, marked APRS-IS
      or RF. Your own filter on top of the range (up to 500 km, 2000 stations).
      Optional sending to APRS-IS.
- [x] **"Your packet was heard"** notifications; aprs.fi and QRZ.com links.
- [x] **Acks for APRS-IS messages** (1.3.1, 1.3.4): when logged in with a
      passcode and "Keep my messages off the internet" is off. H9 OPS never acks
      internet messages.
- [x] **iGate, receive-only** (1.5.0): passes on what your radio hears to APRS-IS.
      NOGATE packets are held back, nothing is sent late, and the Log says what
      happened to each packet.
- [x] **Server by region** (1.5.0), or your own.
- [x] **Line-length cap** (1.5.0): a bad server can't run the app out of memory.
- [x] **Internet packets stay marked** (1.5.0) as APRS-IS after a restart and in
      exported logs.
- [x] **Keeps running with the app closed** (1.3.5): APRS-IS and the automatic
      beacon in a background service, back after a restart.
- [x] **Stations: All · RF · Via** (1.4.3): RF is everything your own radio
      heard, digipeated included; Via is APRS-IS.

### Map

- [x] **Online map as the main map:** OpenStreetMap, USGS Topo or your own
      tiles, offline map underneath, tiles kept on the phone.

### Beacon

- [x] **Beacon to APRS-IS:** fixed interval or SmartBeaconing, fixed position,
      rounding, course, speed and altitude; Send beacon now; your own beacon on
      your list and map.
- [x] **Beacons over the radio too** (1.3.2): over the radio, APRS-IS or both;
      works with no internet.
- [x] **Beacon you can tune and see** (1.4.6): smart beaconing presets or your
      own numbers; a notification after each automatic beacon saying where it
      went or why not.

### Radio setup

- [x] **Program the radio from the app** (1.4.0): channels and settings over Bluetooth
      or USB-C, shared with H9 OPS.
- [x] **Program the radio from a computer:** H9 OPS Desktop 0.7.0 (Linux for now) reads
      and writes channels and every setting. Windows is on the H9 OPS roadmap.

### Getting the app

- [x] **Its own repo:** H9 OPS IS releases live here, H9 OPS releases in
      [H9-OPS](https://github.com/Deadly447/H9-OPS). Obtainium adds each app by
      its own repo URL, no title filter.
