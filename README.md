# Lantern
Avgeek's Best Friend
# Lantern

A cozy, low-data ADS-B flight map for Android phones and tablets. No Google Play services, no third-party libraries.

## Features
- Live aircraft anywhere you pan (up to 250 nm radius per view)
- Callsign, registration, type, ICAO hex, squawk, altitude, ground speed, track and vertical rate
- Emergency squawks (7500, 7600, 7700) shown in red
- Built-in offline map, so map browsing uses no data
- Refresh every 10, 20 or 45 seconds, with smooth movement in between
- Session data counter

## Install
1. Open the **Actions** tab and run **Build APK**.
2. Download **Lantern-apk**, unzip it and install the APK (Android 7.0 or newer).

Each build is signed with a new temporary key, so uninstall the old version before updating.

## Good to know
- ADS-B doesn't broadcast serial numbers. "Look up serial number" opens a web search.
- Coverage depends on volunteer receivers, so some areas and aircraft are missing.
- Not for navigation or safety use.

## Credits and license
The source code is under the MIT License (see `LICENSE`).
Flight data comes from [adsb.fi](https://adsb.fi) and is subject to its terms (personal, non-commercial use, with attribution). The MIT License does not cover it.
Map data is from [Natural Earth](https://www.naturalearthdata.com) (public domain).
