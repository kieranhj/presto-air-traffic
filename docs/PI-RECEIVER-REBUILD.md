# Rebuilding the Pi receiver

How to take the ADS-B receiver Pi apart and put it back together, so the Presto has its feed again.
Written 2026-12-27, before the Pi was borrowed for something else.

**This repository is public.** The house's position, LAN addresses, Wi-Fi details, feeder UUIDs, the
1090MHz UK key and the adsb.im backup file never go in it. This page says where each one is kept.

Sources: fight-or-flight's `docs/RECEIVER-PLAN.md` (R3 and R4, on its `claude/adsb-receiver`
branch) for how it was set up, and the adsb.im v3.0.15 source for menus, backup and restore.
The settings were checked against the backup taken on 2026-12-27.

**The backup** (Config + Graphs) is in `C:\Users\khcon\OneDrive\Projects\adsb-pi-receiver`. Its zip is intact, with
`config.json` (position, altitude, UUIDs and the 1090MHz UK key are all filled in) and the graphs.

## What it was

| | |
|---|---|
| Computer | Raspberry Pi 3 Model B+ |
| Radio | RTL-SDR Blog V3 (RTL2832U + R820T), stock dipole antenna |
| Software | [adsb.im](https://adsb.im) image, v3.0.15 (stable), from set-up on 2026-10-26 to the backup |
| Set-up pages | `http://adsb-feeder.local/` |
| Map and data | `http://adsb-feeder.local:8080/`, `/data/aircraft.json`, `/data/receiver.json` |
| Feeding | adsb.lol, airplanes.live, adsb.fi, 1090MHz UK |

## Before wiping it

**Best: don't wipe it.** Shut down, take the microSD card out, label it and use another card for the
other job. Rebuilding is then: card back in, dongle in, power on, and go to
[Reconnect the Presto](#5-reconnect-the-presto). Still take the backup below, in case the card fails.

- [x] **Download a backup:** System → Backup → **Config + Graphs Backup**. (*Config Backup* leaves
      out the graphs; *Full Backup* adds replay and heatmap history and can be large.) It's a zip
      named `adsb-feeder-config-<site>-<date>.backup`.
- [x] **Open it and check** that `config.json` is inside and not empty.
- [x] **Store it privately**, e.g. OneDrive or a password manager. `config.json` holds the exact
      position, the feeder UUIDs and the sharing key in plain text.
- [x] **1090MHz UK sharing key:** it's in the backup (`FEEDER_1090UK_API_KEY`).
- [ ] Optional: fill in the record below in a private copy. The backup has everything but the
      router's fixed address.
- [ ] **Shut down** from System → Management before pulling the power.

The backup is only the adsb.im configuration. Don't expect it to bring back Wi-Fi details, the root
password or SSH keys: set those again.

### Private record (fill in a copy, not this file)

| Setting | Where on the Pi | Value |
|---|---|---|
| Station name | Setup → Basic | |
| Latitude, longitude | Setup → Basic | also in fight-or-flight's git-ignored `receiver/station.json` |
| Altitude above sea level | Setup → Basic | |
| Time zone | Setup → Basic | `Europe/London` |
| Gain; bias tee | Setup → SDR, click the dongle | `autogain`; off |
| Dongle serial | Setup → SDR | |
| Feeder UUIDs | in the backup's `config.json` | |
| 1090MHz UK key | Data Sharing | |
| airplanes.live map link | the Pi's home page | |
| Anything changed | Setup → Advanced, Setup → Expert | |
| Web login | System → Management | off |
| Fixed address | the router's DHCP reservations | |

## Rebuild

### 1. Write the card

1. Download the **pi-2-3-4-5** image (`adsb-im-raspberrypi64-pi-2-3-4-5-<version>.img.xz`) from the
   [releases](https://github.com/dirkhh/adsb-feeder-image/releases). Take the current stable
   release: v3.0.16 on 2026-12-27. If its restore misbehaves, v3.0.15 matches the original set-up;
   adsb.im doesn't document backups moving between versions.
2. Write it with Raspberry Pi Imager → *Use custom*. **Don't set up Wi-Fi in Imager**: adsb.im
   advises against it.

### 2. Connect and boot

1. Plug in the dongle, on a short USB extension (it's too wide to sit beside the other ports, and
   it's better away from the Pi's noise), and its antenna. Put the antenna **as high as possible**:
   just under the ceiling upstairs did best of the indoor spots.
2. Use a 5 V supply of 2.5 A or more. For PoE, see RECEIVER-PLAN R3.
3. **Ethernet is easiest.** With no network, the Pi starts an open hotspot, `adsb.im-feeder`: join
   it, pick the home Wi-Fi and enter its password.
4. Wait 5 minutes or more, then open `http://adsb-feeder.local/` (or `http://my.adsb.im`).

### 3a. Restore the backup (the usual way)

1. System → **Restore** (also linked from the first set-up page). Upload the `.backup` file.
2. Tick `config.json` and `ultrafeeder/graphs1090/`, and start the restore. It restarts the
   containers.
3. Go through [Feeder settings](#feeder-settings) and check each one came back.

**This is the only way to keep the same feeder UUIDs without retyping them.** A fresh install makes
new random ones, so adsb.lol, airplanes.live and adsb.fi would see a new station and the old
airplanes.live map link would stop following it. Don't run the old card and a restored copy at once.

### 3b. Or set it up by hand (no backup)

1. **Setup → Basic:** station name, latitude, longitude, altitude above sea level, time zone.
2. **Setup → SDR:** click the dongle, set it to **1090**. Gain: `autogain`.
   **Leave *Enable biastee* off**: it puts 4.5 V on the antenna lead, only for a powered amplifier.
3. **Data Sharing:** as below.

### Feeder settings

On **Data Sharing**, then press **Apply**:

| Setting | Value |
|---|---|
| Quick-select | **Individual**. Not *All*: that turned on about 22 feeds, too much MLAT for a Pi 3 |
| Enable MLAT | on |
| Enable privacy flag | **on**, so the station isn't on public maps. (MLAT servers still get the exact position) |
| adsb.lol | on |
| airplanes.live | on |
| adsb.fi | on |
| 1090MHz UK | on, with the emailed sharing key. With the key empty, adsb.im switches it off. Lost key: info@1090mhz.uk |
| Everything else | off |

1090MHz UK's own MLAT hadn't launched on 2026-10-30; turn it on if it has.

### 4. Lock it down

1. **System → Management:** add an SSH public key, or generate a root password, and test it. There's
   no default login.
2. **Then** turn on *Web Authentication* and save the password it shows. Doing it in this order
   avoids being locked out. If you turn it on,
   make sure the Presto still gets its data (step 5): it can't log in.
3. Never open a router port to the Pi.

### 5. Reconnect the Presto

The Presto can't look up `.local` names, so the Pi's address is built into the firmware.

1. On the router, **reserve an address** for the Pi. Wi-Fi and Ethernet have different MAC
   addresses, so changing between them changes the address: reserve the one in use.
2. If it matches `PI_HOST` in `src/secrets.h`, there's nothing to flash. Otherwise change `PI_HOST`
   (`PI_PORT` stays 8080), then `make` and flash (see the [README](../README.md#flash)).

## Check it works

- [ ] `http://<pi address>:8080/data/receiver.json` has `lat` and `lon`. The Presto centres its map
      on them and keeps retrying without them.
- [ ] `http://<pi address>:8080/data/aircraft.json` lists aircraft, and changes on reload.
- [ ] The Presto's top line shows the green dot and "Live", with the radar in the right place.
- [ ] The Pi's home page shows data good for all four feeds, and MLAT good for airplanes.live and
      adsb.fi. MLAT can take a while. adsb.lol's MLAT showed *disconnected* at first set-up; if it
      stays that way, toggle MLAT or restart its container.
- [ ] The privacy flag is still on.
- [ ] After a day, compare the graphs (System → Stats) with the old ones.

No aircraft at all? Check the dongle is listed in Setup → SDR and set to 1090, then the antenna lead.

While the Pi is away the Presto shows its age in red and keeps retrying; that's expected.
