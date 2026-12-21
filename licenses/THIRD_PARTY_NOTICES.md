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

- `LICENSES/WeatherClock-LICENSE.txt`
- `LICENSES/WeatherClock-THIRD_PARTY_NOTICES.md`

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

The licence text is also in `LICENSES/Spleen-BSD-2-Clause.txt`.

## QR Code generator

`main/core/qrcodegen.c` and `qrcodegen.h` are by Project Nayuki, MIT licence:
<https://github.com/nayuki/QR-Code-generator>. The licence text is in
`LICENSES/QR-Code-Generator-MIT.txt`.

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

The firmware distinguishes and attributes the data streams on screen. They
remain subject to their respective providers' terms and availability.

## ESP-IDF / cJSON

Built with Espressif ESP-IDF (Apache-2.0) and its bundled cJSON component
(MIT). See the ESP-IDF distribution for their notices.
