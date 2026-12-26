# Third-party notices

This is a personal, non-commercial holiday-gift project. Portions are adapted
from WeatherClock and remain subject to its non-commercial licence.

## WeatherClock

The RLCD display driver (`components/rlcd/display_bsp.*` and
`display_dma_mode_state.h`), gzip boundary parser (`main/net/gzip.*`), captive
DNS response encoder (`main/net/captive_dns.*`), Wi-Fi NVS key layout, and
parts of the setup flow were adapted from **WeatherClock v1.6.26** by zhwickner:
<https://github.com/wickenzh/ESP32-S3-RLCD-4.2>.

The complete, unmodified licence and notices are in:

- `licenses/WeatherClock-LICENSE.txt`
- `licenses/WeatherClock-THIRD_PARTY_NOTICES.md`

The WeatherClock licence permits personal, educational, research and other
non-commercial use and non-commercial sharing. It **does not allow selling,
paid products/services, or other commercial distribution** without written
permission from its copyright holder. The firmware is therefore appropriate
for an individual gift, not for resale.

## Spleen bitmap fonts

The English UI glyphs are from **Spleen 2.3.0** by Frederic Cambus:
<https://github.com/fcambus/spleen>. Spleen is distributed under the BSD
2-Clause licence. The unmodified BDF sources (6x12, 8x16 and 16x32) and the
licence are kept under `tools/resources/`; the firmware includes only a small
generated bitmap table. The font is drawn at its native cell size (one glyph
pixel per screen pixel), with no scaling or compression.

The licence text is also in `licenses/Spleen-BSD-2-Clause.txt`.

## QR Code generator

`main/core/qrcodegen.c` and `qrcodegen.h` are by Project Nayuki, MIT licence:
<https://github.com/nayuki/QR-Code-generator>. The licence text is in
`licenses/QR-Code-Generator-MIT.txt`.

## TLE SGP4 C++

`main/third_party/sgp4/sgp4_propagator.hpp` is the unmodified single-file
SGP4 near-Earth propagator from **OrbitAR7/tle-sgp4-cpp**
(<https://github.com/OrbitAR7/tle-sgp4-cpp>, commit
`27d7f00bdbf57c8f83a6caa05e87e5494bf47c46`), copyright (c) 2025 Hamoud
Alshammari, MIT licence. The header is based on Vallado et al., “Revisiting
Spacetrack Report #3”, AIAA 2006-6753. It is used for the ISS / CSS
ground-position, ground-track, sunlight/shadow and visible-pass calculations.
The licence text is in
`main/third_party/sgp4/LICENSE` and `licenses/TLE-SGP4-CPP-MIT.txt`.

## Natural Earth

The baked world and five regional land masks derive from Natural Earth 1:50m
land data. Natural Earth is public domain: <https://www.naturalearthdata.com/>.
The copied GeoJSON under `tools/resources/` is only an asset-generation input.

## Data services (not bundled)

- NORAD Tracks Santa map data: <https://www.noradsanta.org/> (internal,
  undocumented map feed; not an official public API).
- ADS-B aircraft and trace data: <https://adsb.lol/>. Open data made available
  under the Open Database License (ODbL) 1.0.
- Callsign route enrichment: <https://www.adsbdb.com/>.
- ISS and CSS (Tianhe) TLE orbital elements (v1.4.2):
  <https://celestrak.org/NORAD/elements/gp.php?GROUP=stations&FORMAT=TLE>.
  Public two-line elements; the device downloads the stations group (1.8 KB)
  about every two hours and computes positions locally with SGP4. No API key is
  used. Position accuracy depends on the age and quality of the published TLE.
- Current sky weather (v1.5.0): <https://open-meteo.com/>; its `/v1/forecast`
  endpoint is called with only the `current` block (temperature, humidity, cloud
  layers, visibility, wind, precipitation, pressure). Data by Open-Meteo.com,
  licensed CC BY 4.0 (<https://open-meteo.com/en/licence>). This project does
  not display hourly/daily forecasts.
- Moonrise and moonset (v1.5.0): MET Norway Sunrise API 3.0,
  <https://api.met.no/weatherapi/sunrise/3.0/moon> and
  <https://www.met.no/en/free-meteorological-data/Licensing-and-credits>
  (CC BY 4.0). Only the two local moonrise/moonset times for the Beijing date
  are displayed; the device identifies itself with a User-Agent.

Sunrise/sunset, solar position and lunar phase are calculated locally in
`main/data/astronomy.{h,cpp}` from the UTC clock and the approximate location;
no external ephemeris is required for those. The `GLOW HINT` shown on SKY TODAY
is this project's own rough heuristic over current cloud layers, visibility,
humidity and precipitation — not data supplied by a weather service and not an
official glowing-sky forecast.
- Approximate local sky-radar location (v1.4.0): the device sends its public IP
  to <https://ipwho.is/> and, only if that fails, to
  <https://freeipapi.com/> or <https://api.ip.sb/geoip>. Only the returned
  city/country and latitude/longitude are kept in RAM for the local aircraft
  query; the IP and Wi-Fi credentials are not stored by this project.

The firmware distinguishes and attributes the data streams on screen. They
remain subject to their respective providers' terms and availability.

## ESP-IDF / cJSON

Built with Espressif ESP-IDF (Apache-2.0) and its bundled cJSON component
(MIT). See the ESP-IDF distribution for their notices.
