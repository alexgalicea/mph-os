<div align="center">

<img src="docs/images/hero.webp" alt="MPH OS: your car's screen, rebuilt" width="100%">

# MPH OS

**A dashboard home screen for Android in-car displays.**<br>
Live engine data, offline maps and directions, music, calls and messages, at a glance. In English and Spanish.

[![Latest release](https://img.shields.io/github/v/release/alexgalicea/mph-os?label=latest&color=38bdf8)](../../releases/latest)
[![Downloads](https://img.shields.io/github/downloads/alexgalicea/mph-os/total?color=6366f1)](../../releases)
![Android 7+](https://img.shields.io/badge/Android-7%2B-34d399)
[![Support on Ko-fi](https://img.shields.io/badge/Ko--fi-support-ff5e5b?logo=ko-fi&logoColor=white)](https://ko-fi.com/alexgalicea)

[**Try it in your browser**](https://alexgalicea.github.io/mph-os/) · [**Download the APK**](../../releases/latest) · [Features](#features) · [Install](#install) · [Coming soon](#coming-soon) · [FAQ](#faq) · [Español](#en-español)

</div>

---

MPH OS turns an Android head unit, tablet or in-car Android setup into a purpose-built car dashboard. Set it
as your Home app and it becomes the screen you drive with: your car's live data, the next turn from Google Maps
or Waze, what's playing and who's messaging, all sized for a glance.

It was built for a **2025 Honda Civic** and works on any Android 7+ device. Honda-specific engine signals work
best on 11th-generation Civics (2022+); standard OBD-II data works on any car from 1996 on.

> **Early release.** Expect rough edges and send feedback through [Issues](../../issues).

## Features

### Everything that matters, one glance
The Cockpit puts your car, the live next turn from Google Maps or Waze, fuel left on arrival and what's playing
on one screen, so you rarely need to switch apps while driving.

<img src="docs/images/feature-cockpit.webp" alt="Cockpit with live engine data, next turn and now playing" width="100%">

Press and hold a panel to **rearrange the Cockpit**: put the map, your car or your music in the big spot, mirror the
layout, and pick what the three small tiles show (fuel, range, speed, RPM, temperatures and more).

### A live map that works without signal
The Cockpit's navigation panel is a live map that follows your car. Save the area around you (10, 20 or 40 km)
and it keeps drawing streets with no signal at all. **MPH OS also finds routes on the device:** search a place, tap
it, and get turn-by-turn directions with spoken turns and automatic rerouting, even offline once your region's road
data is saved. Google Maps and Waze are still one tap away.

<img src="docs/images/feature-map.webp" alt="Cockpit with the live map in the big panel and the next turn" width="100%">

### Drive view: a 3D map from behind your car
Tap **Drive view** on the map and it fills the screen, seen from just behind your car, like a driving game's chase
camera. The car is drawn true to scale and drives smoothly between GPS updates, following the road's curves; where
it sits across the road comes from your GPS, not a guess. Streets have their real number of lanes and lane lines
from OpenStreetMap (double yellow, turn lanes, freeway lanes), sidewalks where there are some, and buildings with
windows and floors at real size. In the U.S. the ground is aerial photos. Headlights light the road at night and
the sky follows the real sunrise and sunset. See-through cards keep your speed, the next turn, music, fuel and
arrival time on top. It's free and works offline wherever the map is saved.

<img src="docs/images/feature-drive.webp" alt="Drive view: a 3D map seen from behind the car at sunset, with speed, next turn and music cards" width="100%">

### Real gauges from your OBD-II port
Tachometer, speed, engine load, throttle, coolant, CVT fluid and battery, live from a Bluetooth OBD-II adapter.
Trouble codes and readiness monitors are a tap away, and alerts pop up if something runs hot.

<img src="docs/images/feature-gauges.webp" alt="Live OBD-II gauges" width="100%">

<table>
<tr>
<td width="50%"><img src="docs/images/feature-energy.webp" alt="Fuel economy graph and range"><br><b>Know your real fuel economy.</b> MPG graph, range from your own driving, cost per mile and automatic fill-up tracking.</td>
<td width="50%"><img src="docs/images/feature-trips.webp" alt="Trip history"><br><b>Every drive, logged.</b> Distance, time, speed, fuel and MPG for each trip, kept on your device.</td>
</tr>
<tr>
<td width="50%"><img src="docs/images/feature-media.webp" alt="Media player"><br><b>Your music, made for the road.</b> Controls for Spotify, YouTube Music and any media app, with up next and play by name.</td>
<td width="50%"><img src="docs/images/feature-phone.webp" alt="Favorites, messages and today's calendar"><br><b>Stay in touch, hands on the wheel.</b> One-tap favorites, messages read aloud with quick replies, today's calendar with directions.</td>
</tr>
<tr>
<td width="50%"><img src="docs/images/feature-call.webp" alt="Incoming call banner"><br><b>Calls that don't take over.</b> Answer or decline from a banner while navigation and music stay on screen.</td>
<td width="50%"><img src="docs/images/feature-hud.webp" alt="Holographic HUD style"><br><b>Make it yours.</b> Ten styles: Classic, HUD, Racing, Minimal, Retro, Luxury and four movie-inspired looks, with automatic night mode at sunset.</td>
</tr>
</table>

<img src="docs/images/feature-styles.webp" alt="Racing, Retro, Neon Rain and Luxury styles" width="100%">

### And more
- **Media player:** the song's own colors, big art, swipe to skip, **lyrics** that follow the song (tap a line to jump
  there; from LRCLIB) and **recently played** to start a song again in the app it played in.
- **Gas nearby:** the closest stations with directions, what you last paid at each, and this week's average for
  your state (U.S. Energy Information Administration). Opens from Energy or when fuel runs low.
- **Severe weather warnings:** National Weather Service alerts that matter on the road (tornado, flash flood,
  severe storm, ice, snow, fog…) for where you are and where you're going, shown and read out.
- **Camera warnings:** a heads-up before license plate readers (such as Flock) and speed cameras ahead, by voice,
  chime or silently, from OpenStreetMap data.
- **Smooth-driving score and mileage export:** a score for every trip, Business or Personal tags, and a CSV export
  for taxes or work.
- **Where did I park:** turn the car off and the spot goes to MPH Connect on your phone, with walking directions back.
- **Settings search:** type what you're looking for at the top of Settings.
- **Internet radio:** stations near you, search by name or genre, favorites; it plays like any music app, so your car's
  own screen and steering-wheel buttons work with it.
- **Music on this phone:** songs, albums and artists stored on the device, with search and shuffle.
- **MPH Connect (beta):** a companion app for your phone. Link it once with a QR code and your car screen shows your
  phone's music, messages and calls, over your Wi-Fi or the phone's hotspot. Download `mph-connect-<version>.apk`
  from the same release.
- **Set up for your car:** pick yours from about 150 models in the U.S. and Latin America (or type the year, make and
  model), so tank size, economy and redline fit it.
- **Drive summary when you park:** distance, time, fuel and MPG against your average.
- **Next turn and now playing on every screen,** in a slim bar wherever you are in the app.
- **Spoken warnings:** overheating, charging, low battery and redline alerts read out over Maps and music.
- **Trouble codes explained:** what each code means, how urgent it is and what to do, offline.
- **Split screen:** Maps or Waze beside a slim MPH OS panel with speed, next turn, fuel on arrival and music.
- **Learned destinations:** one-tap Home, Work and favorites, plus "Heading to…?" suggestions from when you usually go.
- **Driver profiles:** each driver's places, look and preferences switch automatically when their phone connects.
- **Driving mode:** Do Not Disturb while moving (starred contacts still get through); video and typing are locked until you park.
- **Car health:** battery, charging, warm-up, fuel trims and trouble codes rated Good / Watch / Check over your drives.
- **Service tracker:** oil life and maintenance countdowns from your mileage.
- **English and Spanish, US or metric units:** km/h, °C, km, liters, km/L or L/100 km. Auto follows your phone.
- **Demo mode:** try everything with sample data, no car or adapter needed.

## Install

1. Download the latest `mph-os-<version>.apk` from [**Releases**](../../releases/latest).
2. Open it on your Android device and allow installs from your browser or file manager.
3. Optional: set MPH OS as your **Home app** so it opens when the screen turns on.

**What you need**
| | |
|---|---|
| Device | Android 7 or newer: head unit, tablet or in-car Android setup |
| Live car data (optional) | An ELM327-compatible OBD-II adapter. **Bluetooth Classic** (OBDLink MX+, LX…) is fully supported. **Bluetooth LE** (Vgate iCar Pro BLE, vLinker, OBDLink CX…) and **Wi-Fi** adapters are new and in **beta**: please report how yours works in [Issues](../../issues). |
| Next turn and messages | Notification access, asked the first time you use them |
| Offline maps and directions (optional) | A one-time download while on Wi-Fi: about 12–40 MB of map per area, and 30–150 MB of road data for your region |
| MPH Connect (optional) | An Android 8+ phone on the same Wi-Fi as the car screen, or sharing its hotspot with it |

**Updates:** Settings → Updates checks this page for new versions. Android always asks before installing.

**Google Play:** a Play Store version is on the way. It follows Google Play's rules, so a couple of features stay
GitHub-only (recent calls, and updates from this page). This GitHub version always has every feature.

## Coming soon

Planned for upcoming releases. Plans can change.

- **Moving vs parked layouts:** bigger targets and fewer choices while driving.
- **Customizable dock:** drag to reorder and pin your favorite apps and actions.
- **Universal search:** apps, contacts and places in the same box as settings.
- **Widgets:** your favorite apps' widgets on the Cockpit.
- **Weather radar** with the past hour of rain.
- **Smarter suggestions:** the call, music or place you usually pick at this time.

## FAQ

**Does it work with my car?** The app runs on any Android 7+ screen. Standard OBD-II data (speed, RPM, coolant,
fuel and more) works with most cars from 1996 on. Extra Honda signals such as CVT fluid temperature are tuned for
11th-generation Civics.

**Does it replace Android Auto or CarPlay?** It's a home screen for Android screens in the car. It doesn't run
inside Android Auto or CarPlay.

**What data does it collect?** Nothing about you is collected: trips, fuel history and settings are stored on your
device, and MPH Connect talks straight to your phone, encrypted, never through a server. A few features use online
services: weather (Open-Meteo), weather alerts (National Weather Service), map tiles (OpenFreeMap), place search
(Photon), road data for directions (brouter.de), camera locations (DeFlock and OpenStreetMap), gas price averages
(EIA) and the radio directory (Radio Browser), with your location rounded to about 1 km where one is needed.
See the [privacy policy](PRIVACY.md).

**Is the code open source?** Not at the moment. This repository hosts the releases.

## En español

MPH OS convierte tu estéreo Android, tablet o pantalla del auto en un tablero hecho para manejar: datos del motor en
vivo, navegación con Google Maps o Waze, música, llamadas y mensajes. La app está en **español** y usa **km/h, °C,
km/L o L/100 km** (Ajustes → Pantalla → Idioma y unidades; Auto sigue tu teléfono).

**Pruébala en tu navegador:** [alexgalicea.github.io/mph-os/?lang=es](https://alexgalicea.github.io/mph-os/?lang=es)

1. Descarga el `mph-os-<versión>.apk` más reciente en [**Releases**](../../releases/latest) e instálalo (Android 7 o más nuevo).
2. Opcional: ponlo como tu **app de inicio**.
3. Para datos del motor necesitas un adaptador OBD-II compatible con ELM327. Bluetooth clásico funciona; Bluetooth LE y
   Wi-Fi están en **beta**.

**Novedades:** la **vista de manejo** ahora es como la cámara de un juego de carros: tu auto a escala real se mueve
suave con tu GPS, en su carril, con los carriles reales de cada calle, líneas pintadas, aceras y edificios con
ventanas y pisos. El reproductor de música tiene **letras** que siguen la canción y **reproducido recientemente**, y
puedes escoger tu auto entre unos 150 modelos. Antes: gasolineras cercanas con el
promedio semanal de tu estado; alertas de clima severo; avisos de cámaras (lectores de placas y de velocidad); una
puntuación de manejo suave y exportar millaje; y **dónde me estacioné** en MPH Connect. Además: diez estilos, radio
por internet, un mapa en vivo que funciona sin señal, indicaciones paso a paso de MPH OS (también sin conexión) y
**MPH Connect** (beta) para ver la música, los mensajes y las llamadas de tu teléfono en la pantalla del auto.

Es gratis. Si te sirve, puedes apoyar el desarrollo en **[Ko-fi](https://ko-fi.com/alexgalicea)**.

## Support

MPH OS is free. If it makes your drive better, you can support development on
**[Ko-fi](https://ko-fi.com/alexgalicea)** ☕

## Credits

Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, map tiles by
[OpenFreeMap](https://openfreemap.org/) © [OpenMapTiles](https://openmaptiles.org/). Directions by
[BRouter](https://github.com/abrensch/brouter) (MIT). Place search by [Photon](https://photon.komoot.io/) (komoot).
Radio stations from [Radio Browser](https://www.radio-browser.info/). Weather from [Open-Meteo](https://open-meteo.com/).
Aerial photos from [USGS The National Map](https://www.usgs.gov/programs/national-geospatial-program/national-map)
(USDA NAIP). Lyrics from [LRCLIB](https://lrclib.net/). 3D rendering with [three.js](https://threejs.org/) (MIT).

## Safety and license

Set things up while parked and keep your eyes on the road. Engine values come from your car's diagnostic data and
may be wrong or late; don't rely on them for safety.

Free for personal, non-commercial use under the [MPH OS End-User License](LICENSE.md). Not affiliated with or
endorsed by Honda, Apple or Google. Screenshots show sample data.
