# Santa Sleigh Radar · 圣诞老人雷达

**A standalone NORAD Santa tracker and everyday sky radar for the Waveshare ESP32-S3-RLCD-4.2.**<br>
**运行在微雪 ESP32-S3-RLCD-4.2 上的单机圣诞老人追踪器与日常天空雷达。**

[中文](#中文) · [English](#english) · [中文产品页](https://airdiode.github.io/Santa-Sleigh-Radar/) · [English product page](https://airdiode.github.io/Santa-Sleigh-Radar/en/) · [下载 / Download v1.7.0](https://github.com/airdiode/Santa-Sleigh-Radar/releases/tag/v1.7.0)

![Santa Sleigh Radar in its warm-coloured enclosure, showing a flight screen on a reflective display](media/device-photo-1600.webp)

*实拍（2026-12-21，当时固件 v1.3.0）：`FLIGHT FALLBACK` 北欧航班画面。 / Real device (21 Dec 2026, older v1.3.0 firmware): the Nordic-flight fallback screen.*

![Three Santa Sleigh Radar screens: local air radar, space-station World map, and SKY TODAY](media/overview-v160.webp)

*界面预览（部分页面）：本地空中雷达、空间站页、SKY TODAY。400×300，图示放大 2 倍；新的 SPLIT FLAP 页见下。 / Partial screen previews at 2×: local air radar, Space Stations and SKY TODAY; see the new SPLIT FLAP page below.*

## 中文

圣诞季里，它会到点自动切到 **NORAD Tracks Santa** 的官方雪橇轨迹；飞行窗口之外，它是一台扫描附近真实飞机的本地雷达，还有空间站页、SKY TODAY 和 SPLIT FLAP 翻牌温湿度页。无需手机 App 或账号。

- **🎅 圣诞追踪** — 显示下一站、坐标、已飞时间、返回倒计时，以及最近 90 分钟、最多 19 个点的航迹，约每 20 秒更新。窗口内只采用 NORAD 的 `id=Santa` 官方实体；即使 NORAD 出错，也不会用普通航班顶替。
- **✈️ 本地空中雷达** — 以公网 IP 的城市级位置为中心，扫描 100 NM 内的真实 ADS-B 飞机：旋转扫描线、最近最多 12 架，`SWEEP HIT` 面板显示呼号、机型、高度、速度、距离、方位/航迹和航线。约每 5 分钟更新。它是近似城市位置，不是 GPS，也不是本地机场的完整航班表。
- **🛰 国际空间站与中国空间站** — 固定 WORLD 地图上的 ISS（实线）和天和（虚线）轨迹，夜侧点阵与 `SUN` 太阳直射点；未来 7 天的下一次可见过境、`SUNLIT` / `SHADOW`、周期、每天圈数、在轨天数、TLE 累计圈号和年龄。TLE 来自 CelesTrak，在板端用 SGP4 推算。
- **🌤 SKY TODAY** — 日期与北京时间、日出日落/白昼/太阳正午、月相与月升月落、当前天气（温度、体感、湿度、风、能见度、云层、降水、气压）。天气只读 Open-Meteo 的 `current`，**没有预报**。`GLOW HINT` 是由当前云层等条件算出的启发式提示，不是可靠的朝霞晚霞预报。
- **🕒 SPLIT FLAP 翻牌时钟** — 机场翻牌式黑底白字：`HH:MM:SS`、日期 `SAT 26 DEC 2026`，以及板载 SHTC3 读到的 `TEMPERATURE` / `HUMIDITY`。每 10 秒本地读取（I²C 0x70，SDA13/SCL14），不依赖 Wi‑Fi/定位；页面只显示日期时间和温湿度。
- **🔁 五页自动轮播** — 非圣诞期如果没人按键，每 30 秒按 本地雷达 → 休季说明页 → 空间站页 → SKY TODAY → SPLIT FLAP → 本地雷达 自动切换；短按 `BOOT` 选页后停留并重新计时，短按 `KEY` 也重新计时。NORAD 圣诞模式不自动切页。
- **⏱ 时间就是模式开关** — 窗口从 NORAD 根表读取，配合 NTP 北京时间自动切源，不用模式键。2026 年窗口：12 月 24 日 19:00 起飞，12 月 25 日约 18:14 返回。
- **🗺 12 个手工视角，两种自动跟图（仅 NORAD）** — `AUTO` 按 Santa 当前位置选熟悉的大区；`FOLLOW` 只考虑包含当前位置、且覆盖最近 90 分钟航迹至少 40% 的区域，覆盖点最多者胜，平手取更小的地图，都不满足则回 `WORLD`。
- **🖥 400×300 1-bit 反射屏** — 无背光、原生像素字体；适合窗边、台灯下等明亮处。板载主／备用 2.4 GHz Wi-Fi，长按 `KEY` 约 5 秒可重配网。

**按键**

| 操作 | 结果 |
| --- | --- |
| 短按 `BOOT`（NORAD） | 循环地图视角：`AUTO → FOLLOW → 12 个手工地图 → AUTO` |
| 按住 `BOOT` 约 1.5 秒后松开（NORAD） | 立刻回到 `AUTO` |
| 短按 `BOOT`（非圣诞期） | 下一页：本地雷达 → 休季说明页 → 空间站页 → SKY TODAY → SPLIT FLAP；停在该页并重新开始 30 秒计时 |
| 短按 `KEY` | 刷新当前数据，并重新开始 30 秒轮播计时 |
| 按住 `KEY` 约 5 秒 | 清除 Wi-Fi，重启进入配网热点 |

配网热点密码是 `12345678`；连上 `SantaSleigh-XXYY` 后打开 `http://192.168.4.1/`，在英文页面填 2.4 GHz Wi-Fi。

**下载与刷写**

v1.7.0 仅适用于 Waveshare ESP32-S3-RLCD-4.2（16 MB Flash / 8 MB PSRAM），不是通用 ESP32 安装包。推荐从 [v1.7.0 Release](https://github.com/airdiode/Santa-Sleigh-Radar/releases/tag/v1.7.0) 下载 `santa-sleigh-v1.7.0-release.zip`：内含固件、`START-HERE.md`、完整手册、礼物卡、许可和 `SHA256SUMS.txt`。

- `santa_sleigh_v1.7.0_app.bin`：app-only 镜像，写到 `0x20000`；想保留现有 Wi-Fi/NVS 时使用。
- `santa_sleigh_v1.7.0_merged.bin`：16 MB 整片镜像，写到 `0x0`；用于全新或清空过的板子。

刷写前先读包里的 `START-HERE.md`，并核对 SHA-256。`merged` 镜像不要刷到别的板子。更完整的介绍、实拍和界面图在[中文产品页](https://airdiode.github.io/Santa-Sleigh-Radar/)。

## English

During the NORAD flight window it switches automatically to **NORAD Tracks Santa**'s official sleigh trail. Outside the window it is a local desk radar for real aircraft nearby, with a Space Stations page, SKY TODAY and a SPLIT FLAP flip-board temperature/humidity page. No phone app or account is required.

- **🎅 Santa tracking** — next stop, coordinates, elapsed time, return countdown, and a 90-minute trail with up to 19 points, refreshed about every 20 seconds. Only the official NORAD `id=Santa` entity is used; if NORAD fails inside the window, an ordinary flight is never substituted.
- **✈️ Local air radar** — centred on the city-level position from your public IP, it scans live ADS-B aircraft within 100 NM: a rotating sweep, up to 12 nearby aircraft, and a `SWEEP HIT` panel with callsign, type, altitude, speed, distance, bearing/track and route. Refreshes about every 5 minutes. City-level approximation, not GPS, and not a complete airport board.
- **🛰 ISS and China Space Station** — ISS (solid) and Tianhe (dashed) trails on a fixed WORLD map, night stippling and a `SUN` subsolar marker; next visible pass within 7 days, `SUNLIT` / `SHADOW`, period, orbits/day, days in orbit, TLE revolution number and age. TLEs come from CelesTrak and SGP4 is computed on-device.
- **🌤 SKY TODAY** — date and Beijing time, sunrise/sunset/daylight/solar noon, moon phase and moonrise/moonset, current weather (temperature, feels-like, humidity, wind, visibility, cloud layers, precipitation, pressure). It reads only Open-Meteo's `current` block — **no forecast**. `GLOW HINT` is a heuristic over current clouds and visibility, not a reliable dawn/sunset glow forecast.
- **🕒 SPLIT FLAP flip clock** — airport-style white-on-black tiles for `HH:MM:SS`, the date `SAT 26 DEC 2026`, and `TEMPERATURE` / `HUMIDITY` from the onboard SHTC3. Read locally every 10 seconds (I²C 0x70, SDA13/SCL14), with no Wi-Fi/location/NTP dependency; only date/time and climate are shown.
- **🔁 Five-page auto loop** — off-season and with no input, it advances every 30 seconds: Local radar → Off-season → Space stations → SKY TODAY → SPLIT FLAP → Local radar. A short `BOOT` selects a page and restarts the timer; a short `KEY` also restarts it. NORAD mode never auto-cycles its views.
- **⏱ The clock is the mode switch** — the flight window is read from the NORAD root file and evaluated against NTP Beijing time; no mode button is needed. In 2026: launch 24 December 19:00, return around 18:14 on 25 December.
- **🗺 12 manual views, two automatic follow modes (NORAD only)** — `AUTO` picks a familiar broad region from Santa's current position; `FOLLOW` requires a view containing the current position and at least 40% of the last 90 minutes' trail, highest coverage wins, ties go to the smaller map, otherwise `WORLD`.
- **🖥 400×300 1-bit reflective screen** — no backlight and native pixel fonts; best near a window or lamp. Primary/backup 2.4 GHz Wi-Fi slots; hold `KEY` about 5 seconds to reconfigure.

**Controls**

| Button | Result |
| --- | --- |
| Tap `BOOT` (NORAD) | Cycle map views: `AUTO → FOLLOW → 12 manual maps → AUTO` |
| Hold `BOOT` about 1.5 s, then release (NORAD) | Return to `AUTO` immediately |
| Tap `BOOT` (off-season) | Next page: Local radar → Off-season → Space stations → SKY TODAY → SPLIT FLAP; stays there and restarts the 30 s timer |
| Tap `KEY` | Refresh the current source and restart the 30 s page timer |
| Hold `KEY` about 5 s | Clear Wi-Fi and restart into the setup hotspot |

The setup hotspot password is `12345678`; join `SantaSleigh-XXYY`, open `http://192.168.4.1/` and enter a 2.4 GHz Wi-Fi network on the English page.

**Download and flash**

v1.7.0 is only for the Waveshare ESP32-S3-RLCD-4.2 (16 MB Flash / 8 MB PSRAM), not a generic ESP32 installer. Download `santa-sleigh-v1.7.0-release.zip` from [Release v1.7.0](https://github.com/airdiode/Santa-Sleigh-Radar/releases/tag/v1.7.0). It includes the firmware, `START-HERE.md`, the manuals, gift card, licences and `SHA256SUMS.txt`.

- `santa_sleigh_v1.7.0_app.bin`: app-only image, write at `0x20000`; keeps existing Wi-Fi/NVS.
- `santa_sleigh_v1.7.0_merged.bin`: 16 MB full image, write at `0x0`; for a new or erased board.

Read `START-HERE.md` and verify SHA-256 before flashing. Do not flash the merged image to another board. See the [English product page](https://airdiode.github.io/Santa-Sleigh-Radar/en/) for the full illustrated overview.

## Repository / 仓库

This repository is the public product page and release channel. It contains the static site (`index.html`, `en/index.html`, `style.css`), previews (`media/`), site assets (`assets/`), third-party licences (`licenses/`) and this README. Firmware packages are attached to GitHub Releases.

本仓库是公开产品页和发布渠道；包含静态站点、预览、站点素材、第三方许可和这份 README，固件包放在 GitHub Releases。

**It does not host the firmware source code**, build trees, tools, tests, or private Wi-Fi/NVS backups.<br>
**这里不托管固件源码**、构建目录、工具、测试或私人 Wi-Fi/NVS 备份。

- [中文产品页](https://airdiode.github.io/Santa-Sleigh-Radar/) / [English product page](https://airdiode.github.io/Santa-Sleigh-Radar/en/)
- [Airdiode product collection](https://airdiode.github.io/) / [产品集主页](https://airdiode.github.io/)
- [Releases](https://github.com/airdiode/Santa-Sleigh-Radar/releases) / [所有发布](https://github.com/airdiode/Santa-Sleigh-Radar/releases)
- `og.html` — source for `assets/og.png` (not linked from the site) / 站点分享图源文件

## Licences / 许可与来源

This is a personal, non-commercial holiday gift project. It is **not an official NORAD, U.S. Department of Defense or WeatherClock product**, and is not endorsed by them. The NORAD route comes from the feed used by the official map; nearby flights come from adsb.lol with routes from adsbdb; space-station TLEs come from CelesTrak; current weather comes from Open-Meteo's `current` block (CC BY 4.0); moonrise/moonset come from MET Norway (CC BY 4.0). These are third-party endpoints with no SLA. Do not use the project for real aviation navigation, operations or safety decisions.

这是个人、非商业的节日礼物项目，**不是 NORAD、美国国防部或 WeatherClock 的官方产品**，也不代表任何机构背书。NORAD 路线来自官方地图使用的数据流；附近航班来自 adsb.lol，航线来自 adsbdb；空间站 TLE 来自 CelesTrak；当前天气来自 Open-Meteo 的 `current` 区块（CC BY 4.0）；月升月落来自 MET Norway（CC BY 4.0）。这些都是没有 SLA 的第三方接口。不要用于真实航空导航、运营或安全决策。

Reused WeatherClock code (RLCD driver, gzip, captive DNS, Wi-Fi/NVS layout and parts of the setup flow) is provided under the *ESP32-S3 RLCD 4.2 Weather Clock Non-Commercial Source License*: personal, educational, research and other non-commercial use only. Other notices and licence texts are in `licenses/`. Firmware is provided as-is, without warranty.

复用的 WeatherClock 代码（RLCD 显示驱动、gzip、captive DNS、Wi-Fi/NVS 布局与部分配网流程）按 *ESP32-S3 RLCD 4.2 Weather Clock Non-Commercial Source License* 提供，仅限个人、教育、研究及其他非商业用途。其余来源说明和许可证原文在 `licenses/`；固件按“现状”提供，不附带担保。

- [WeatherClock licence](licenses/WeatherClock-LICENSE.txt) · [WeatherClock notices](licenses/WeatherClock-THIRD_PARTY_NOTICES.md)
- [Santa Sleigh Radar third-party notices](licenses/THIRD_PARTY_NOTICES.md)
- [SGP4 propagator (OrbitAR7/tle-sgp4-cpp) — MIT](licenses/TLE-SGP4-CPP-MIT.txt)
- SHTC3 temperature/humidity: local hardware read on I²C 0x70 (SDA13/SCL14); no cloud service involved.
- [Spleen 2.3.0 bitmap fonts — BSD 2-Clause](licenses/Spleen-BSD-2-Clause.txt)
- [QR Code Generator — MIT](licenses/QR-Code-Generator-MIT.txt)
