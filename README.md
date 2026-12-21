# Santa Sleigh Radar · 圣诞老人雷达

**A standalone NORAD Santa tracker and Nordic flight radar for the Waveshare ESP32-S3-RLCD-4.2.**<br>
**运行在微雪 ESP32-S3-RLCD-4.2 上的单机圣诞老人追踪器与北欧航班雷达。**

[中文](#中文) · [English](#english) · [中文产品页](https://airdiode.github.io/Santa-Sleigh-Radar/) · [English product page](https://airdiode.github.io/Santa-Sleigh-Radar/en/) · [下载 / Download v1.3.0](https://github.com/airdiode/Santa-Sleigh-Radar/releases/tag/v1.3.0)

![Santa Sleigh Radar in its warm-coloured enclosure, showing UAL83 DEL to EWR on a reflective screen](media/device-photo-1600.webp)

*实机照片（2026-12-21）：`FLIGHT FALLBACK` 北欧航班画面，右下角是 NORAD 起飞倒计时。 / Real device (21 Dec 2026) in Nordic-flight fallback, with a NORAD launch countdown.*

![Three Santa Sleigh Radar screens: Nordic flight fallback, NORAD Santa tracking, and Wi-Fi setup](media/overview.webp)

*界面预览：北欧航班兜底、NORAD 圣诞追踪、Wi-Fi 配网。400×300，图示放大 2 倍；NORAD 画面为 2026 路线模拟。 / Screen previews at 2×: flight fallback, NORAD tracking, and Wi-Fi setup. The NORAD view is a 2026-route simulation.*

## 中文

圣诞季里，它会到点自动切到 **NORAD Tracks Santa** 的官方雪橇轨迹；飞行窗口之外，它是一台北欧空域桌面雷达，显示挪威／北极方向的真实航班。无需手机 App 或账号。

- **🎅 圣诞追踪** — 显示下一站、坐标、已飞时间、返回倒计时，以及最近 90 分钟、最多 19 个点的航迹，约每 20 秒更新。窗口内只采用 NORAD 的 `id=Santa` 官方实体；即使 NORAD 出错，也不会用普通航班顶替。
- **✈️ 北欧航班兜底** — 用 adsb.lol 的实时 ADS-B 航班和 adsbdb 的航线数据，优先挪威／北极方向；显示呼号、机场、城市、高度、地速和航迹，约每 5 分钟更新。这是选中的一架航班，不是本地机场的完整航班表。
- **⏱ 时间就是模式开关** — 设备每次从 NORAD 根表读取飞行窗口，配合 NTP 北京时间自动切换，不用按模式键；排期不是写死的。2026 年窗口：12 月 24 日 19:00 起飞，12 月 25 日约 18:14 返回。
- **🗺 12 个手工视角，两种自动跟图** — 手工视角：WORLD、EUROPE、NORDIC、UK & IRELAND、CENTRAL EUROPE、N.AMERICA、USA、CANADA、ARCTIC、ASIA、EAST ASIA、OCEANIA。`AUTO` 按当前位置选熟悉的大区；`FOLLOW` 只考虑包含当前位置、且覆盖最近 90 分钟航迹至少 40% 的区域，覆盖点最多者胜，平手取更小的地图，都不满足则回 `WORLD`。
- **🖥 400×300 1-bit 反射屏** — ST7305，无背光，黑白点阵地图与原生像素字体。适合窗边、台灯下等明亮处；它在黑暗里不会发光。
- **📶 板载配网** — 主／备用 2.4 GHz Wi-Fi 槽位，换路由器不用重新刷固件。`KEY` 长按约 5 秒可清除 Wi-Fi，重启后进入 `SantaSleigh-XXYY` 配网热点。

**按键**

| 操作 | 结果 |
| --- | --- |
| 短按 `BOOT` | 循环切换地图视角：`AUTO → FOLLOW → 12 个手工地图 → AUTO` |
| 按住 `BOOT` 约 1.5 秒后松开 | 立刻回到 `AUTO` |
| 短按 `KEY` | 立即刷新当前数据源 |
| 按住 `KEY` 约 5 秒 | 清除 Wi-Fi，重启进入配网热点 |

配网热点密码是 `12345678`；连上后打开 `http://192.168.4.1/`，在英文配网页面填入 2.4 GHz Wi-Fi。

**下载与刷写**

v1.3.0 仅适用于 Waveshare ESP32-S3-RLCD-4.2（16 MB Flash / 8 MB PSRAM），不是通用 ESP32 安装包。推荐从 [v1.3.0 Release](https://github.com/airdiode/Santa-Sleigh-Radar/releases/tag/v1.3.0) 下载 `santa-sleigh-v1.3.0-release.zip`：内含固件、`START-HERE.md`、完整手册、礼物卡、许可和 `SHA256SUMS.txt`。

- `santa_sleigh_v1.3.0_app.bin`：app-only 镜像，写到 `0x20000`；想保留现有 Wi-Fi/NVS 时使用。
- `santa_sleigh_v1.3.0_merged.bin`：16 MB 整片镜像，写到 `0x0`；用于全新或清空过的板子。

刷写前先读包里的 `START-HERE.md`，并核对 SHA-256。`merged` 镜像不要刷到别的板子。更完整的介绍、实拍和界面图在[中文产品页](https://airdiode.github.io/Santa-Sleigh-Radar/)。

## English

During the NORAD flight window it switches automatically to **NORAD Tracks Santa**'s official sleigh trail. Outside the window it is a Nordic-airspace desk radar showing real flights to and from Norway and the Arctic. No phone app or account is required.

- **🎅 Santa tracking** — next stop, coordinates, elapsed time, return countdown, and a 90-minute trail with up to 19 points, refreshed about every 20 seconds. Only the official NORAD `id=Santa` entity is used; if NORAD fails inside the window, an ordinary flight is never substituted.
- **✈️ Nordic flight fallback** — live ADS-B flights from adsb.lol with routes from adsbdb, preferring Norway/Arctic routes. Shows callsign, airports, cities, altitude, ground speed and trail, refreshed about every 5 minutes. This is one chosen aircraft, not a complete local airport board.
- **⏱ The clock is the mode switch** — the flight window is read from the NORAD root file and evaluated against NTP Beijing time; it is not a hard-coded date and never needs a mode button. In 2026: launch on 24 December at 19:00, return around 18:14 on 25 December.
- **🗺 12 manual views, two automatic follow modes** — manual views: WORLD, EUROPE, NORDIC, UK & IRELAND, CENTRAL EUROPE, N.AMERICA, USA, CANADA, ARCTIC, ASIA, EAST ASIA, OCEANIA. `AUTO` picks a familiar broad region for the current position. `FOLLOW` only considers regional views containing the current position and at least 40% of the last 90 minutes' trail; the highest coverage wins, ties go to the smaller map, and otherwise it falls back to `WORLD`.
- **🖥 400×300 1-bit reflective screen** — ST7305, no backlight, stippled maps and native pixel fonts. Best by a window, a desk lamp or in bright light; it does not glow in the dark.
- **📶 On-device Wi-Fi setup** — primary and backup 2.4 GHz slots, so changing routers does not need a reflash. Hold `KEY` for about 5 seconds to clear Wi-Fi and restart into the `SantaSleigh-XXYY` setup hotspot.

**Controls**

| Button | Result |
| --- | --- |
| Tap `BOOT` | Cycle views: `AUTO → FOLLOW → 12 manual maps → AUTO` |
| Hold `BOOT` for about 1.5 s, then release | Return to `AUTO` immediately |
| Tap `KEY` | Refresh the current data source immediately |
| Hold `KEY` for about 5 s | Clear Wi-Fi and restart into the setup hotspot |

The setup hotspot password is `12345678`; join it, open `http://192.168.4.1/`, and enter a 2.4 GHz Wi-Fi network on the English setup page.

**Download and flash**

v1.3.0 is only for the Waveshare ESP32-S3-RLCD-4.2 (16 MB Flash / 8 MB PSRAM), not a generic ESP32 installer. Download `santa-sleigh-v1.3.0-release.zip` from [Release v1.3.0](https://github.com/airdiode/Santa-Sleigh-Radar/releases/tag/v1.3.0). It includes the firmware, `START-HERE.md`, the manuals, gift card, licences and `SHA256SUMS.txt`.

- `santa_sleigh_v1.3.0_app.bin`: app-only image, write at `0x20000`; use it to keep your existing Wi-Fi/NVS.
- `santa_sleigh_v1.3.0_merged.bin`: 16 MB full image, write at `0x0`; for a new or erased board.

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

This is a personal, non-commercial holiday gift project. It is **not an official NORAD, U.S. Department of Defense or WeatherClock product**, and is not endorsed by them. The NORAD route comes from the feed used by the official map; flight data comes from adsb.lol and routes from adsbdb. These are unofficial web endpoints with no SLA. Do not use the project for real aviation navigation, operations or safety decisions.

这是个人、非商业的节日礼物项目，**不是 NORAD、美国国防部或 WeatherClock 的官方产品**，也不代表任何机构背书。NORAD 路线来自官方地图使用的数据流；航班来自 adsb.lol，航线来自 adsbdb。这些都是没有 SLA 的非官方网页接口。不要用于真实航空导航、运营或安全决策。

Reused WeatherClock code (RLCD driver, gzip, captive DNS, Wi-Fi/NVS layout and parts of the setup flow) is provided under the *ESP32-S3 RLCD 4.2 Weather Clock Non-Commercial Source License*: personal, educational, research and other non-commercial use only. Other notices and licence texts are in `licenses/`. Firmware is provided as-is, without warranty.

复用的 WeatherClock 代码（RLCD 显示驱动、gzip、captive DNS、Wi-Fi/NVS 布局与部分配网流程）按 *ESP32-S3 RLCD 4.2 Weather Clock Non-Commercial Source License* 提供，仅限个人、教育、研究及其他非商业用途。其余来源说明和许可证原文在 `licenses/`；固件按“现状”提供，不附带担保。

- [WeatherClock licence](licenses/WeatherClock-LICENSE.txt) · [WeatherClock notices](licenses/WeatherClock-THIRD_PARTY_NOTICES.md)
- [Santa Sleigh Radar third-party notices](licenses/THIRD_PARTY_NOTICES.md)
- [Spleen 2.3.0 bitmap fonts — BSD 2-Clause](licenses/Spleen-BSD-2-Clause.txt)
- [QR Code Generator — MIT](licenses/QR-Code-Generator-MIT.txt)
