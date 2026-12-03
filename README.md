# OBD Mobile

A free, read-only car diagnostics and logging tool that runs in Chrome on Android. Plug in a Bluetooth LE OBD-II adapter, open the page, and you get live data, fault codes, ECU information, fuel logging and ECU snapshots. There's no app to install, no account and no server.

**Open it:** https://ajwnz1.github.io/obd-mobile/

Made by **[Boost & Bytes NZ](https://www.youtube.com/@boostandbytesnz)**: videos on DIY diagnostics, this project and more.

## What it does

| Tab | What you get |
|---|---|
| **Live** | Every standard reading your car supports (rpm, speed, trims, lambda, temperatures, rail pressure and more) as tiles and a 60-second chart. Record to CSV. Keeps the screen on. |
| **Snapshot** | Reads stored values from the engine ECU over UDS (service 22). *Quick* reads the decoded values; *Full* reads every known ID for that ECU. |
| **Fuel** | Log fill-ups. Two fills to the click in a row give true L/100 km from the pump. |
| **Codes** | Stored and pending OBD codes, plus engine and transmission fault memory with status (UDS service 19). |
| **Info** | VIN, readiness monitors, km since codes cleared, ignition and drive-cycle counters, monitor ratios, ECU part number, software and engine code. |
| **Data** | Export or share snapshots (.jsonl), fill-ups and live logs (.csv). Import a sweep file for full snapshots on another car. |
| **Help** | How it all works, in the app. |

## What you need

- **Chrome on Android.** It uses Web Bluetooth, which iPhones and iPads don't allow in web pages.
- **An ELM327-compatible Bluetooth LE adapter.** Tested with the Vgate iCar Pro BLE 4.0. Classic-Bluetooth-only adapters won't work. Wi-Fi and USB adapters aren't supported in the browser.
- A petrol car with OBD-II/EOBD. UDS features (snapshots, fault memory) work best on CAN cars such as most 2008+ VW Group models.

## Getting started

1. Plug the adapter in and turn the ignition on.
2. Open the page in Chrome and tap **Connect adapter**. If your adapter isn't listed, tap **All devices**.
3. Allow Chrome the "Nearby devices" permission when Android asks.
4. Optional: in Chrome's menu, tap **Add to Home screen** so it opens like an app.

Want a look first? Tap **Demo** for a simulated van.

## Decoded values

Most ECU data IDs are manufacturer-specific and undocumented. They've been worked out by sweeping the ECU and checking values against the dash and real drives. Decoded values only switch on for engine ECUs they've been checked on:

| ECU part number | Vehicle | Confirmed | Being worked out |
|---|---|---|---|
| 06J906021AC | VW T6 2.0 TSI (CJKB, Bosch MED17) | Odometer, ECU distance (m), engine starts, ignition and OBD drive cycles, km since codes cleared | Several counters, and an event log with km stamps |

Other cars still get Live, Codes, Info, Fuel and identification snapshots.

## Decode with AI

Most ECU data IDs aren't documented anywhere, and an AI assistant such as Claude is a good partner for working them out. The workflow that decoded the T6 values above:

1. Take a **Full snapshot** (ignition on, engine off) before and after something happens: a drive, a fill-up, a cold start.
2. Note what happened: km driven, litres pumped, what the dash showed.
3. Export the snapshots, plus any live log, from the **Data** tab and give them to the AI along with your notes.
4. Ask it which IDs moved in step with km, starts, time or fuel, and what scaling fits.

Every snapshot export starts with an `_about` field describing the format, the ID ranges and what's already decoded, so the AI knows what it's reading. Then check its guesses against the next drive or fill-up before trusting them. Some candidates look right for one trip and fail on the next.

### Export formats

- **Snapshots (.jsonl):** one JSON object per line: `time`, `vin`, `ecu` (part number), `kind`, `dids` (hex ID → raw response bytes), `km_since_clear`, `ign_cycles`, `min_since_clear`.
- **Live log (.csv):** `timestamp`, `elapsed_s`, then one column per reading (rpm, speed, ltft1 and so on) in the units shown on screen.
- **Fill-ups (.csv):** `time, km, litres, full, cost, counter_16CC, note` (`counter_16CC` is the raw value of ID 16CC at the fill, T6 only).

## Contribute ECU data

The decoded values only cover ECUs someone has collected data for. You can help add yours:

1. Take a few **Full snapshots** around real events: a drive, a fill-up, a cold start. Note what happened and what the dash showed.
2. In **Data → Share for decoding**, fill in the car details and tap **Make share file**.
3. [Open a "Submit ECU data" issue](https://github.com/AJWNZ1/obd-mobile/issues/new?template=ecu-data.yml) and attach the file.

**Your vehicle's identity stays private.** The share file is made on your phone with the VIN, ECU serial numbers, production data and workshop codes removed. The app then checks the VIN appears nowhere in the file before handing it to you. Nothing is uploaded automatically: you choose what to post. The file keeps the ECU part number, odometer readings and engine data, which is what decoding needs.

Confirmed values go into the next version for everyone with that ECU, credited to contributors who want a mention.

## Safety and privacy

- **Read only.** It never clears codes, codes modules, runs tests or changes settings.
- **Don't use it while driving.** Start it before you go, or let a passenger use it.
- **Your data stays on your phone** in Chrome's storage. The page has no server and sends nothing anywhere. Clearing Chrome's site data deletes it, so export what you want to keep.
- Not affiliated with any vehicle maker. Use at your own risk.

## Companion laptop tools

The Python tools `obd_logger.py` (live dashboard and logger) and `vw_discover.py` (ECU sweep, logging and analysis) do the heavy lifting on a laptop. Snapshot exports from this page use the same format, so they can be analysed there.
