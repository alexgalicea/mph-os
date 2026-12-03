# MPH OS privacy policy

_Last updated: December 3, 2026_

MPH OS is a home screen for Android in-car displays. It is built to work on your device, without accounts,
ads or tracking. This policy covers the MPH OS app from Google Play and from this repository's Releases.

## What stays on your device

Everything MPH OS records or reads is kept on your device and is never uploaded by MPH OS:

- **Car data** from your OBD-II adapter: gauges, trips, fuel economy, fill-ups, car health, trouble codes.
- **Your settings**: places (Home, Work, favorites), driver profiles, appearance, shortcuts.
- **Contacts, calendar and notifications** (now playing, next turn, messages, calls), read only to show them on
  screen while you drive. MPH OS does not store message contents.
- **Microphone** audio, used only when you tap the mic to dictate a reply or a music request. Speech is turned into
  text by your device's speech recognition service, under that service's own terms.
- **Camera** images, shown live on screen when you open the camera view. Nothing is recorded.
- **Music files** on your device, read only to list and play them in Media → On this phone.
- **Downloaded maps and road data** for offline maps and directions, and the places you picked as destinations.
- **MPH Connect** (optional): what your linked phone shares with your car screen (music, messages, calls) goes
  directly between the two devices over your local network or the phone's hotspot, encrypted with a key made
  when you pair them. It never passes through a server. This includes where you parked: when the car turns off,
  the spot is sent only to your linked phone.

You can erase all of it by clearing MPH OS's storage or uninstalling the app.

## What leaves your device

- **Weather**: your approximate location (rounded to about 1 km) is sent to
  [Open-Meteo](https://open-meteo.com/en/terms) to get the forecast. No other data is sent with it.
- **Weather alerts** (optional, Settings → Navigation): your approximate location, and your route's destination
  when you have one, both rounded to about 1 km, are sent to the U.S. National Weather Service
  ([api.weather.gov](https://www.weather.gov/documentation/services-web-api)) every 10 minutes while the app is open.
- **Camera warnings** (optional): camera locations are downloaded in large areas so your exact position isn't sent:
  license plate readers from [DeFlock](https://deflock.me/) (regions of 20° by 20°) and speed cameras from
  OpenStreetMap through the [Overpass API](https://overpass-api.de/) (a box of about 5° around you; when that server
  is busy, the public Overpass mirrors at overpass.private.coffee and overpass.kumi.systems). Warnings are worked
  out on your device.
- **Gas nearby**: stations come from the map tiles below. The weekly average price is downloaded from the
  [U.S. Energy Information Administration](https://www.eia.gov/) (nothing about you is sent), and your state is
  looked up from your approximate location (rounded to about 1 km) through Photon. Live prices open GasBuddy, under
  its own policy, only if you tap it.
- **Map** (Cockpit live map, offline areas): map tiles are downloaded from [OpenFreeMap](https://openfreemap.org/)
  for the area shown or the area you choose to save. Like any web request, this reveals your device's IP address
  and which area's tiles are fetched.
- **Drive view**: in the U.S., aerial photos are downloaded from
  [USGS The National Map](https://www.usgs.gov/programs/national-geospatial-program/national-map) for the area
  shown, which, like the map tiles, reveals your device's IP address and the area. Lane counts for the streets
  around you come from OpenStreetMap through the same Overpass API servers as camera warnings, one map tile (a
  box of about 2 km) at a time, kept on your device for a month.
- **Lyrics** (on by default; "Turn off lyrics" in the media player's Lyrics panel): while the media player is open,
  the playing song's title, artist, album and length are sent to [LRCLIB](https://lrclib.net/) to find its lyrics.
  Found lyrics are kept on your device, so a song is asked for once.
- **Place search** (Where to?): what you type and your approximate location (rounded to about 1 km, to rank
  nearby results first) are sent to [Photon](https://photon.komoot.io/) by komoot. Searches without signal use
  only places saved on your device.
- **Directions**: routes are worked out on your device. The road data for your region is downloaded once from
  [brouter.de](https://brouter.de/) when you ask for it.
- **Internet radio**: your approximate location (rounded to about 1 km) is sent to the
  [Radio Browser](https://www.radio-browser.info/) directory to list nearby stations; the station you play streams
  from that station's own server.
- **Update checks** (the version from this repository only): the app asks GitHub whether a newer release exists.
  The Google Play version is updated by Google Play instead.
- **Links you tap**, such as opening Google Maps, Waze, a web search for a trouble code, or Ko-fi, open in those
  apps or your browser under their own privacy policies.

MPH OS has no analytics, no advertising, no crash reporting service and no accounts. We don't sell or share data.

## Permissions

Each permission is asked the first time you use the feature that needs it, and the feature simply stays off if
you decline:

| Permission | Used for |
| --- | --- |
| Location | Night mode at sunset, weather and weather alerts, the live map, Drive view and directions, camera warnings, gas nearby, where you parked, nearby radio stations, and GPS speed for the driving lock when no OBD adapter is connected |
| Bluetooth | Connecting to your OBD-II adapter and recognizing which driver's phone is connected |
| Contacts, Phone | Favorites and one-tap calling |
| Calendar | Today's events with directions |
| Microphone | Dictated replies and "play something" requests |
| Camera | The live camera view |
| Notification access | Now playing, next turn, messages and calls on the dashboard |
| Do Not Disturb access | Optional driving mode |
| Music and audio (files) | Playing music stored on the device (Media → On this phone) |
| Nearby devices on your local network | Wi-Fi OBD-II adapters and linking with MPH Connect on your phone |

## Children

MPH OS is meant for drivers and is not directed at children under 13.

## Changes and contact

If this policy changes, the new version will be posted here with a new date. Questions? Open an
[issue](https://github.com/alexgalicea/mph-os/issues).
