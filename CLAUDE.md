# Notes for Claude: ZLG EPC-M6G2C Debian kit

**Branch nep-fw-20230903** (NEP firmware 20230903, minor 23, the "New"
unit). Branched from nep-fw-20210303 on 2026-11-06; shared fixes are made on
nep-fw-20210303 and merged here. Everything below the next paragraph
describes the Old unit (firmware 20210303) unless it says otherwise.

New unit (2026-11-06): same EPC-M6G2C hardware and serial PLC module
(comm_device=0, plc_module=1, single phase). Factory system: root@
192.168.1.241 (NAND). SD system: debian@192.168.1.239, hostname NEP-yyyyy
(serial not recorded here), web interface on port 80 (--switch done), local-only
on, local weather. Findings:
- NEP's web app is byte-identical to 20210303's. The boot script
  /usr/local/bin/gateway renames index.php, index.html and nep/index.php to
  .bak unless /root/Gateway/web_profile has INTERNAL_WEB other than "off";
  ZLG's lighttpd then answers 403. zlg-web-port uses CI3's own index.php,
  so it works unchanged.
- New cloud links: gateway-mqtt-nep (mqtts://broker.nepviewer.com:8883;
  zlg-mqtt.service is skipped when ZLG_LOCAL_ONLY=1, via zlg-chroot
  local-only-off) and cron critical_alert.php (POSTs to nepviewer.com;
  dropped in local-only). New local cron jobs: handleMin.php, jitter.sh
  delays; plc.sh in cron (dropped, as on Old).
- The boot script also sets plc_module from the serial number's second
  digit, unpacks /usr/lib/lib.tar.gz (MQTT libraries) and links the
  US/EU MQTT client; zlg-chroot strips its program starts, mqtt included.
- Both units' plc_id.conf list the same 24 inverters (0x33xxxxxx ...).
  Until 2026-11-06 the New unit was out of power-line range of them and
  the Old unit ran them. That evening the user put the New unit into
  production in the Old one's place (see "Production moved to the New
  unit"); live readings confirmed on 2026-11-07. Don't stop its zlg-plc
  for tests now.
- Found here and fixed in shared code: on a fresh install zlg-chroot
  starts before install-web.sh installs PHP 8.4, so the cron scripts kept
  PHP 5 and NEP's Yahoo wea; install-web.sh now restarts zlg.target when
  the PHP 8.4 wrapper isn't mounted.

Build kit for a Debian 13 (trixie, armhf) SD-card image for the ZLG M6G2C-256LI
module (i.MX6UL, 256 MB DDR3L, Spansion S34ML02G2 NAND) in a ZLG EPC-M6G2C box.
The box is an NEP solar gateway: 12 dual-panel microinverters, reported as 24
modules (`data/1`-`24`) plus the gateway itself (`data/0`). README.md is the
user documentation; this file is the working context.

## State (2026-11-05)

Everything works on the board ("Old", the production unit until 2026-11-06;
see "Production moved to the New unit" below):
U-Boot 2024.01 (own board port), Linux 6.12.115, trixie, watchdog, Ethernet,
Wi-Fi (TL-WN823N, rtl8xxxu; TL-WN722N, ath9k_htc, since 2026-11-07),
NAND (read-only partitions, BCH strength 4 via `fsl,use-minimum-ecc`),
display (Tianma TM043NBH02, RGB565 via patches/linux/0001), touch, beeper,
RTC (holds UTC), spidev.

NEP's gateway software runs unchanged from a copy of the factory rootfs in
`/srv/zlg` (board-files/zlg/, README section 7): zlg-chroot.service plus
zlg-{plc,pctrl,hmi,httpd,cron}.service. Verified: inverter data, LCD, web
status page, Today/Hour/Month/Year charts, "Last updated". Local-only mode is
on (`ZLG_LOCAL_ONLY=1`, no cloud uploads).

## Facts that cost time to establish

- Watchdog: external CAT82x on GPIO5_IO00, ~1.1-1.6 s. U-Boot feeds it
  (cyclic, 200 ms); Linux gpio-wdt moved to subsys_initcall_sync; kernel
  trimmed and LZO-compressed; systemd takes over at ~3.5 s.
- Kernel 6.12: `ARCH_FORCE_MAX_ORDER=10` (meaning changed in 6.4; keeps CMA at
  16 MiB). Fragment merged into the minimal defconfig, every line verified.
- The PLC link on this unit is a serial module on UART2, `/dev/ttymxc1`,
  9600 8N1 (`engineer.cfg`: comm_device=0, plc_module=1). The MI200E modems
  are not used (ZLG's own driver also fails their self check here). A
  re-implementation of NEP's MI200E driver exists (board-files/linux/drivers/
  nep-mi200e.c, module plc_mi200e_o) and is off by default
  (`M6G2C_ENABLE_MI200E=0`).
- Time: ZLG's system kept local time labelled UTC, and NEP's code depends on
  it (local strings in min.dat, strtotime() epochs + 8 h fudge in charts, cron
  at local hours). zlg-time.so (LD_PRELOAD, no libc, raw syscalls) shifts
  CLOCK_REALTIME for ZLG's programs by /run/zlg/utcoffset; TZ=UTC0 and PHP
  date.timezone=UTC as on ZLG's system. The web views had
  `new Date(t*1000-28800000)`; zlg-chroot rewrites those lines.
- Inside /srv/zlg, stand-ins (`/m6g2c/bin`) block commands that would disturb
  Debian (ifconfig changes, killall except gateway-*/nsync/php, date -s,
  modprobe, wpa_supplicant, ...); `reboot` restarts zlg.target (NEP's
  day_clean.sh reboots at 01:00).
- Web live values come from SysV shm (keys 1234, 4321) written by
  gateway-plc; per-inverter boxes come from nep/static/local/<n>_status,
  written by `gdata.sh -> /opt/lsync -> php proxy` (local, every 4 min).
  Cloud upload is only `my_nsync -> php remote` (nepviewer.com).
- "Old" (20210303) runs an older NEP version than "New" (no
  gateway-mqtt-nep; local web enabled; `gateway-pctrl` runs once with
  check_interval=0). Services skip programs a version lacks (ExecCondition).

LCD graph pages (Today's, 7 days', Monthly, Lifetime Energy) illegible
(2026-12-31/2027-01-01, the user's photos): text ~5x too large, the graph
squeezed. gateway-hmi (Qt 4.8.6 QWS, Qwt 6.0) sizes the graphs' point-size
fonts by the framebuffer's size in mm; the kernel reports the panel's real
95x54 (device tree). No size at all (Qt then assumes 72 dpi) is still ~2.5x
too large. zlg-hmi.service now sets QWS_DISPLAY=LinuxFb:mmWidth=480:
mmHeight=272 (1 mm per pixel); buttons, Summary and Setting don't change.
Reproduced and checked on the workstation with NEP's own binary: qemu-arm
binfmt + bwrap over a copy of /srv/zlg's lib, usr/lib, usr/local and
root/Gateway/phase_1, a preload faking /dev/fb0 (a file) and creating the
missing shared memory, clicks through a FIFO as MouseMan. What ZLG's own
kernel reported isn't known.
Installed on the New unit 2027-01-01 (only /etc/systemd/system/
zlg-hmi.service; a copy under /usr/local/share/zlg there, if any, and the
spare still have the old one); the user confirmed all four pages.

## Web interface on Debian's lighttpd + PHP 8.4 (2026-11-06)

board-files/zlg/web/ (README 7a): zlg-web-port (PHP, runs on the board)
converts /srv/zlg/root/Gateway/nep -> /srv/zlg/www (CI 2.1.3 -> 3.1.13 with
CI3's config files + NEP's settings, Ucfirst controllers, tokenizer-based
count()/implode()/sort()/shmop_read() -> zlg_ compat functions,
bareword array subscripts ($pos[y]) -> quoted keys (quote_bareword_keys;
skips string interpolation, heredocs and true/false/null; NEP's uncaught
Status::spos() fatal on PHP 8 was why Manage Layout never saved panel
positions, and php -l can't catch a run-time-only error),
#[AllowDynamicProperties], jQuery 3 + Migrate, blockUI 2.70). zlg-web-fpm
(chroot /srv/zlg, www-data, zlg-time.so preloaded) + zlg-web (lighttpd,
port ZLG_WEB_PORT, 8080 until install-web.sh --switch). Deps pinned in
fetch-deps.sh (deps/ is git-ignored).

The footer shows "Version 1.11.1-chill633" (1.00 until 2026-11-15, 1.10 after
the Configure page, 1.11 since 2026-12-25, after the Overview layout fix,
1.11.1 since 2026-12-31, after the Modules count fix;
bumped at the user's request; zlg-web-port replaces the echo
of NEP's /opt/config/version, which NEP's info and log pages still read).

base_url must be a full URL (built from HTTP_HOST in config.php): NEP calls
redirect(base_url()."..."), and CI3's redirect() prepends the base again to
anything without "://" (a relative '/nep/' broke Manage layout, login and
settings redirects with 404s).

Findings: controllers/proxy.php is php_screw-encrypted (dropped);
status2.php declares class Status (dead); misetup is not served.
zlg-time.so needed __clock_gettime64 / __time64 / __gettimeofday64 for
Debian 13 armhf programs.

Testing without the board: Debian's armhf PHP 8.4 / lighttpd .debs unpacked
over work/rootfs-trixie and run with qemu-arm-static -L (TCP instead of unix
sockets, host paths in lighttpd.conf, no chroot as non-root). Every page
renders; remaining warnings were missing test data.

Manage Layout changes not showing on the Overview (2026-12-25, the user's
report): saving worked; the Overview fetched static/local/<n>_pos/ and
zoom/ without a timestamp (Manage Layout adds one), and lighttpd sends
Last-Modified but no Cache-Control, so browsers may reuse an old copy (by
heuristic up to ~10 % of the file's age: days). zlg-web-port now adds the
timestamp there too. Reproduced and checked in headless Chromium against a
local stand-in with the same headers; installed on the New unit the same day,
confirmed by the user.

Overview "Modules: 45" with 22 modules listed (2026-12-31, the user's
report): modcount was right (22). NEP's status.php then adds one per ID line
in plc_id.conf, Inverter0 (the gateway) included: 22 + 23. "22\n"++ counts
on PHP 8 (reproduced); on PHP 5 it presumably did nothing (not run).
zlg-web-port now removes that loop (modules_count_once); a before/after
conversion of NEP's bundle differs only there. Installed on the New unit the
same day: the page shows 22.

Status (2026-11-06): deployed and switched to port 80 (install-web.sh
--switch); ZLG's zlg-httpd is off. Checked page by page against ZLG's
server; the user confirmed everything in the browser.

Problems found on the board, now fixed in the kit:
- php-fpm and lighttpd can't reopen /proc/self/fd/2 or /dev/stderr when
  stderr is the journal's socket: php-fpm logs to syslog, lighttpd has no
  server.errorlog.
- ZLG's rootfs has no /usr/share/zoneinfo; Debian's PHP then throws
  "Timezone database is corrupt" or segfaults. zlg-chroot bind-mounts the
  host's zoneinfo read-only.
- jQuery 3: .attr("checked")/.attr("value") return attributes (the status
  page's auto-refresh never ran, forms read stale values) and .live() is
  gone; zlg-web-port converts them to .prop()/.val()/$(document).on().

Panels 9 and 10 (one inverter; 23 and 24 on the New unit, see "Production
moved to the New unit") read 0 with status 8000: that inverter is
physically unplugged, not a fault.

ZLG's command-line PHP runs on Debian's PHP 8.4 too (zlg-chroot
php84_setup): host /usr bind-mounted ro at /srv/zlg/m6g2c/host/usr, a
wrapper (own ld-linux + --library-path) bind-mounted over
/opt/php5/bin/php, one generated ini (/m6g2c/php84.ini; Debian's conf.d
symlinks don't resolve inside). serialize_precision=14 (PHP 5's float
output; also in php-fpm.conf). Verified on the board: proxy's 127 output
files identical to PHP 5's apart from timestamps; gene.sh reports OK.
wea queries Yahoo YQL (shut down 2019), so the weather was already empty.
install.sh no longer re-enables zlg-httpd once ZLG_WEB_PORT=80.

Front-end libraries (2026-11-06): Highcharts 13.1.1 (fetch-deps.sh, npm,
pinned) + js/zlg-highcharts.js (24-hour axis labels as Highcharts 2 did;
served at /zlg-web/local/); simpletooltip -> jQuery UI .tooltip() with
escaped titles keeping <br/>; Modernizr removed (no CSS used it); masonry JS,
poshytip and infinitescroll were never loaded. lighttpd 403s NEP's copies of
all replaced libraries. Only day_view uses Highcharts; status4/status3 views
aren't loaded by any controller.

Browser testing: headless Firefox (snap) driven over Marionette (a small
Python client; profile under ~/snap/firefox/common), probing
Highcharts.charts and jQuery UI widget instances, plus screenshots.

Weather (2026-11-06): zlg-weather.php (Open-Meteo, IPv4 only because the
user's LAN advertises NAT64 v6 addresses that don't route) mounted over
/opt/php5/bin/wea; CA bundle copied to /m6g2c/ca-certificates.crt (ZLG's are
from 2015). Location from /root/Gateway/location (woeid, lon, lat) or
ZLG_WEATHER_LAT/LON; the factory value is near Jinan, China. The board has
ZLG_WEATHER_LAT / ZLG_WEATHER_LON (the user's location) in /etc/default/zlg.
zlg-web-port restores the status page's weather line (adds #wt to NEP's empty
ui-state-highlight bar, uncomments uw()); the Info page (info/index) shows it
too, linked as "Weather" after Layout in the menu (added by the port). The
port adds lang_navi_Weather and lang_weather_map_today to NEP's english,
japanese and chinese nep_lang.php (keeping CRLF/BOM) and points the Info
page's hard-coded English labels at NEP's lang_weather_map_* keys. The
language follows engineer.cfg "language" (0 en, 1 ja, 2 zh), read by
status/index into the session. web/Googlemaps.php replaces NEP's Google Static Maps
library (maps.google.cn, no key) with an OpenStreetMap iframe, same API,
position from weather.conf first. The port lints application files with
php -l (--no-lint for qemu tests); it caught nothing before because a
repeated #[AllowDynamicProperties] is a compile error, not a parse error.

## Weather from a local weewx station; local NTP (2026-11-10)

The user's weewx station: weewx 5.4, NeoWX Material skin (HTML only, no
JSON), Davis Vantage Vue (no sky or solar sensor, so no "Sunny/Cloudy":
the conditions are the current readings, the user's choice), at
weather.home.arpa (A 192.168.1.253; DNS also returns a NAT64 AAAA, hence
IPv4-only fetches). The user installed the kit's report on it.
- board-files/zlg/weewx/zlg-json: skin.conf + zlg.json.tmpl (Cheetah,
  ToDate, fixed units via ValueHelper conversions and .json(); fields
  dateTime, time, outTemp_F, outHumidity, windSpeed_mph, windDir,
  rainRate_inh, dayRain_in, dayHigh_F, dayLow_F, sunrise, sunset). Report
  [[ZlgJson]] with HTML_ROOT = /var/www/html/weewx (weewx's default, the
  user's request); the first install wrote elsewhere (404) until the user
  fixed HTML_ROOT. `weectl report run ZlgJson` writes it at once. Running
  pip/weewx code on the workstation was blocked by auto mode; the template
  was checked against weewx 5.4's source (units.py, almanac.py) instead.
- zlg-weather.php: url in /m6g2c/weather.conf -> weewx path; conditions
  e.g. "57°F, 61% RH, calm" ("Rain x in/h" first while raining, the day's
  rain last); stale (> 30 min, the station's Date header minus dateTime:
  the gateway's own clock is shifted by zlg-time.so) -> "Station offline
  since HH:MM"; failures keep the last file. zlg-weather.timer
  (*:2/10, ExecCondition grep ^url weather.conf) in install.sh's wants.
- Source switch (the user's request): ZLG_WEATHER_SOURCE (weewx |
  openmeteo; unset = weewx if ZLG_WEATHER_URL is set) + ZLG_WEATHER_URL in
  /etc/default/zlg. zlg-chroot weather_conf() writes weather.conf (url
  only for weewx; lat/lon); `zlg-chroot weather` rewrites it and fetches
  once. zlg-admin weather.get (open) / weather.set (login): normalizes
  IP/name/URL to http://host/zlg.json, probes the station's zlg.json
  first, edits /etc/default/zlg (zlg_default_set: replaces VAR= or #VAR=,
  refuses shell characters), runs zlg-chroot weather. Page side: Weather
  controller (save), views/zlg/weather_source.php injected by zlg-web-port
  after the #weather table of NEP's info_view (radio "Open-Meteo, with
  map" / "Local Weewx", station field, login box, "Logged in for
  changes." + Log out; Zlg_admin::page_ok accepts info/index).
  Googlemaps.php returns no map when weather.conf has a url (verified: no
  openstreetmap.org requests). The user tested switching both ways and
  Log out on .239.
- Deployed on the New unit (.239) by copying single files and
  `install-web.sh --rebuild` (no apt, readings untouched), not by this
  checkout's install.sh: it would install nep-fw-20210303's nep-firmware
  over the board's 20230903. The board has no install.sh in
  /usr/local/share/zlg. Its /etc/default/zlg: ZLG_WEATHER_SOURCE=weewx,
  ZLG_WEATHER_URL=http://weather.home.arpa/zlg.json (lat/lon kept).
  The deploy leftovers (~/zlg-weather-deploy, ~/zlg-wsrc, ~/zlg-update,
  the .bak-weather / .bak-20261111 copies) were already gone when checked
  on 2026-11-15; no backup files remain in /usr/local, /etc/default or
  ~debian. The reserve (.238) has none of this yet.
- Outbound audit (2026-11-10, the user's question): with Local Weewx only
  NTP was left (plus apt when run). Browser check of Overview, Energy
  Output (/nep/output/day/0), Weather, Wi-Fi, Modules, Advanced: every
  request to the gateway. NEP's views keep a commented-out nepviewer.com
  logo (header_view, HTML comment), a PHP-commented weather.com string and
  a Wikipedia link (General settings, click only).
- Local NTP on .239 (the user's choice): the router 192.168.1.1 serves NTP
  (stratum 3, within a few ms of the public pool; a rapid second query
  gets a stratum-0 rate-limit reply); the DHCP lease names no NTP server.
  /etc/systemd/timesyncd.conf.d/local-ntp.conf: NTP=192.168.1.1,
  FallbackNTP= (empty). Synced (-5.6 ms). README section 7 documents the
  drop-in for a running gateway.
- Build option (2026-11-11, the user's request): NTP_SERVERS (config.env;
  site value in local.env, space-separated IPs/host names, checked against
  [A-Za-z0-9.:-]) and NTP_FALLBACK (default 0). 03-rootfs.sh writes the
  same drop-in (FallbackNTP= unless NTP_FALLBACK=1); empty = Debian's pool,
  no drop-in. README 5a. Tested by running the block against a scratch
  rootfs (empty, one server, two with fallback, a bad value); no image built
  with it yet. The user's local.env doesn't set it yet. There is no
  install-time switch for a running board (the manual drop-in covers it).

## README (2026-11-06)

The user edits the README's wording; keep their decisions:
- Title: "... for the NEP BDG-256 Gateway (ZLG M6G2C-256LI)". Two summary
  paragraphs open it (old ZLG system -> Debian 13 / Linux 6.12 / U-Boot
  2024.01; lighttpd + PHP 8.4, CI3, jQuery 3, Highcharts 13; misetup taken
  off the network; weather and map restored), then "## The build kit".
- Tested state is described as done: the Old unit needs no
  re-checking; section 4's factory-dump steps are only for other units or
  carriers; section 9 lists what was tested and what wasn't (MI200E, ENET1,
  CAN, UART7/8, ADC, WPA3-only Wi-Fi). Don't reintroduce "confirm/verify
  before relying on it" wording for this unit.
- Section 3: the boot switch is under the corner of the LCD, NVRAM -> SD;
  the SD slot is under the case on the LCD side, contacts facing the board,
  the case needs a small cutout; use a high-endurance microSD card. The
  fallback via ZLG's NAND U-Boot (and the /boot format note) was removed on
  request.
- The serial console is output only (TX + GND); log in over SSH via
  Ethernet or Wi-Fi (5a). After section 7's setup, zlg-hmi owns tty1.
- 5a Wi-Fi: the dongle goes in the USB-A port on the bottom of the Gateway.
  Since 2026-11-07 (the user's decision): recommend replacing NEP's
  TL-WN823N with a TL-WN722N v1 (AR9271), on a short USB-A extension
  because it doesn't fit in the weatherproof housing. NEP's "BDG WiFi
  Booster" (CF-WR302S, plug-in repeater with Ethernet) is mentioned but not
  recommended (the user: poor solution, another AP on the home network).
- Sections run in order: 5a Wi-Fi, 5b Display, 5c MI200E, 6, 7 NEP software
  with its subsections 7a web interface and 7b Home Assistant over MQTT
  (since 2026-11-15; subsections
  are lettered from a, as 4a under 4), 8 Layout, 9 What has been tested.
  Script comments and zlg-chroot's error message say "README section 7";
  03-rootfs.sh's comment says "7a". The board's installed copies are
  current (installed after the renumbering).
- 7a: with the same NEP version as the branch's gateway, run
  install-web.sh --switch right away; compare on port 8080 only for a
  different NEP version.

Declined by the user: baking a /srv/zlg snapshot into the image and
building without NAND (M6G2C_ENABLE_NAND=0). zlg-import from the NAND stays.

## Shared fixes from the New unit (2026-11-06)

Made on nep-fw-20210303 and merged into nep-fw-20230903:
- Local-only mode (ZLG_LOCAL_ONLY=1) also cuts firmware 20230903's cloud
  links: zlg-mqtt.service has `ExecCondition=zlg-chroot local-only-off`
  (skips gateway-mqtt-nep, MQTT to broker.nepviewer.com:8883), and
  zlg-chroot drops the critical_alert.php cron line along with my_nsync.
  Harmless on 20210303, which has neither.
- install-web.sh restarts zlg.target when /srv/zlg/opt/php5/bin/php isn't
  the PHP 8.4 wrapper: on a fresh install zlg-chroot starts before PHP 8.4
  is installed, so the cron scripts kept PHP 5 and NEP's dead Yahoo wea.
  README 7a describes this restart and the firmware check after the board
  install commands; section 9 records the firmware check and hostname
  (NEP-xxxxx) on the Old unit.
- README: firmware 20230903 and the New unit in the top note and in 7a.

## Outbound traffic and blocked pages (2026-11-06)

What the gateway itself contacts (asked by the user): api.open-meteo.com
hourly (weather, HTTPS, IPv4), Debian's NTP pool (systemd-timesyncd),
deb.debian.org / security.debian.org only when apt runs (install-web.sh or
by hand; apt-daily timers off, APT_DAILY=0), and DHCP/DNS to the router.
The Weather page's OpenStreetMap map is loaded by the viewer's browser,
not the gateway. Cut by local-only: my_nsync/remote, gateway-mqtt-nep,
critical_alert.php. NEP's binaries are closed source; one snapshot of the
New unit showed no outside connections. Offered but not done: a day-long
outbound connection log, an outbound firewall.
Since 2026-11-10 the New unit uses Local Weewx and the router for NTP, so
it contacts nothing outside the LAN except apt when run (see "Weather from
a local weewx station").

Email reports on the Old unit: off. /opt/config/report has r1-r3, a1, a2
all 0; the recipient would come from /opt/config/general (`email`), which
doesn't exist; gene.sh only builds the reports via curl to /nep/report/*
and sets /tmp marker files that nothing reads (NEP's send.sh /
send_alert_*.sh cron lines are commented out in ginit.sh).
/opt/config/email holds NEP's factory mail settings, not the user's. The
New unit is the same (checked 2026-11-06: report all 0, no general file,
send lines commented out in ginit.sh). The report controller's send() uses
smtp_host from that file.

zlg-web-port blocks (routes to status) home/info, home/show, maildebug and
report/send; README section 7 lists them, the outbound connections and the
email-report findings. The routes use `(?i)`: CodeIgniter finds the
controller file by ucfirst() and PHP methods are case-insensitive, so
without it /nep/Home/info and /nep/Maildebug/index were still reachable.
Verified on both units with variants (Report/send, report/SEND, ...);
/nep/report/day etc. still work (gene.sh needs them).

## Power-line modem and inverter discovery (2026-11-06)

Read from the binaries and scripts only; nothing was run.
- The Old unit's PLC module is an Eastsoft ES1642 (its 2021 gateway-plc and
  plc_set know only ES1642). gateway-plc sets a network password and PLC
  address on it at start-up, so it likely only exchanges frames within its
  own network: passive listening would probably show only the user's own
  inverters (not confirmed). Firmware 20230903 also supports the ES1670
  (a CCO with a node whitelist built from plc_id.conf and a route table).
- Inverters answer polls; finding unconfigured ones needs an active scan.
  Only firmware 20230903's plc_set has it: `plc_set -p 00000 -m EXT`
  broadcasts to address 00000 and writes answering nodes to plc_new.conf
  (also comm_id.conf); /usr/local/bin/scan_plcid wraps it (kills
  gateway-plc, N rounds). plc_new.conf exists on neither unit, so no scan
  has run. The Old unit's plc_set only sends commands to a configured index
  (-j -p -i -c -d -k -r). Running the new plc_set -m on the Old unit: not
  done, not recommended without a reason (stops readings, transmits
  broadcasts, untested with the old files, contains code that writes
  plc_id.conf: back it up first; inverters only answer in daylight).
- Offered to the user and not chosen for now: a day-long logging
  pass-through of /dev/ttymxc1 (pty relay, two ~1-minute gaps in the
  readings).
- PVG = NEP's PVG-2 module-level rapid-shutdown devices with monitoring;
  the user has none (comm_device=0, pvg_scanner=0). gateway-scan (Qt scanner
  for PVG IDs), pvg_scan_code, pvg_tx_code and pvgtxcode/ are for them and
  irrelevant here.
- /usr/local/bin/sys_ctrl (20230903) broadcasts on/off to all inverters:
  with comm_device=0 via `plc_set -p 00000 -z -c 0001...b0...` (on) or
  `...01...` (off). Nothing runs it; never run it.

## misetup: inverter grid settings (2026-11-06)

Read from both units' copies (nep/misetup: HTML/JS + proxy.cgi); nothing
was run and the copies were deleted.
- misetup is the page that reads and writes the microinverters' grid
  settings. proxy.cgi (not served by the
  new web server) takes mod/pwd/ind/cmd and runs `plc_set -j -p PWD -i
  IDX -c HEX`. mod: 1 read, 2 write, 3 count inverters, 4 "Setup Mode"
  (kills gateway-plc: the modem serves one program; readings stop), 5
  reboot, 6 reload the list. Extended (1547 advanced) values go through
  proxy.js mread_extend/mwrite_extend.
- setting/*.conf: 41 grid profiles, US ones US-240, US-240-1547A,
  US-240-RULE21, US-HECO-240 plus 208 V variants. Fields: fre/fref
  (50/60 Hz; Japan-50Hz and Japan-60Hz differ only in these and the
  frequency limits), grid code, voltage trips (smaxv, maxv, maxv2/maxtv2,
  maxv3/maxtv3, minv3/mintv3, minv2/mintv2, minv, sminv), frequency trips
  (smaxf ... sminf with times), pwr, rect, and for 1547/Rule 21 db_offset,
  pwrf_ctrl, vwat_ctrl, wvar_p*q*, vvar_offset_v1-v4, vvar_q1q2,
  vvar_ctrl, ac_ref, vnorm, ramp_delay, temperature_max.
- Command: 34 bytes starting 00 01; byte 7 grid, 8 power, 10 minv, 11
  maxv, 13 maxv2, 15 maxv3, 16 minf, 17 maxf, 18/19 suppress, 24-25 maxv
  clearing times, 30 sminv, 31 smaxv. Voltage byte = |V - MID_V_200| *
  ac_v_gain / 4 (other divisors for some grids); ac_v_gain from plc.conf
  AC_V_Gain* (Old unit: 17.468, 17.447, 33.65, 17.447, 39.05, 39.05,
  14.89); power byte = pwr / power_gain (2, 4, 20 or 40).
- The model comes from the inverter ID's first two hex digits. The user's
  inverters start with 33 = 800B in the 20230903 misetup (ac_v_gains[3],
  power_gain 4). **The Old unit's (20210303) misetup has no 33 case**: it
  falls back to ac_v_gain 1.0 and power_gain 2, so a write from it would
  encode the voltage trips ~17x too low (tripping a 240 V grid) and the
  power limit doubled. Never write settings with the Old unit's misetup;
  the 20230903 copy handles the 800B.
- 20230903 adds custom profiles (save_as_custom_conf.php,
  set_para_profile.php, para_profile.txt), mi_set_code and mi_repeat_set.
- Baseline read on 2026-11-08 (user approved) through the kit's Advanced
  page on the New unit: all 24 modules, basic (0001) and extended (0002),
  raw replies in ~/Working/nep-local/mi-baseline-20261108.txt and
  /var/lib/zlg-admin/ on the board (they contain module IDs: never commit).
  Modules 23/24 reply all zeros (the unplugged inverter); 3-22 identical;
  1/2 (one inverter) differ in reply bytes 15, 19 and 39. Replies echo the
  module ID in bytes 4-7 and 10-13.
- The odd decoded values, worked out 2026-11-08 (code + baseline only):
  the inverters report grid 6 (byte 14). The 2023 decoder (proc(), and the
  encoder vacset()/freqset() as its inverse) handles grid 6 with fixed
  tables: maxv = 270 + b/10, minv/minv2 = 200 - b (gain 1, hence -18 V
  and 26 V), f = fre +- b/10 (fre = the page's Grid Frequency field). The
  2021 decoder handled grid 6 like grid 1: V = 220 +- b*4/ac_v_gain
  (17.447 for "33"), f = 60 +- b/32. The bytes fit the 2021 scheme
  exactly: 0xae/0xc0/0xda = 40.0/44.0/50.0 V, 0x30/0x36/0x90 =
  1.5/1.69/4.5 Hz, i.e. OV 260 V (stage 1), 264 V; UV 170 V (180 V on
  module 1/2's minv/sminv), 170 V; OF 61.5, 64.5 Hz; UF 58.3, 55.5 Hz;
  rect 600 s; pwr 760 W. No NEP profile (2021 or 2023, incl. custom)
  matches byte for byte: likely factory settings. Inverter version bytes
  8-9 = c9 8b. If the old encoding is the inverters', a 2023-page write of
  US-240-1547A would put VAC_MIN at ~199 V instead of 108 V.
- Decision (2026-11-08): the user expects no answer from NEP (questions
  about older firmware get "update to the latest"), so the question was
  dropped from the vendor report. Documentation search: NEP's BDM-800
  datasheet (signaturesolar.com, BDM-550/650/800/1000-070824) gives only
  the window 211-264 Vac / 59.3-60.5 Hz (adjustable), UL 1741-SA/SB; the
  BDM-600x manual has no trip table; manualshive/manuals.online blocked.
  The 2023 reading is physically impossible (-18 V, 74.4 Hz), the 2021
  one plausible (264 V = the datasheet maximum). Settled by the test below.

## 800B 2021 encoding: test, page, calibration (2026-11-08)

- One-inverter test (user approved, module 3; tool /tmp/mitest.php on .239,
  deleted 2026-11-08): byte 0x46 in OV1 (cmd byte 15) = 236.05 V in the 2021
  encoding tripped the inverter with error 0x40 (AC RMS over) at a 242 V
  grid. The 800B (IDs 33) use the 2021 encoding. Error codes are hex bit
  flags (BDG-256 manual 7.6: bit 4 freq over, bit 6 AC RMS over, bit 15
  PLC comm).
- Encoding: V = 220 +- b*4/17.447 (161.5-278.5 V; an under-limit must be
  below 220 V); f = nominal +- b/32 Hz; trip times one 16-bit word per
  pair, (fast*10)<<11 | (slow*10) (fast <= 3.1 s, slow <= 204.7 s, 0.1 s
  floor); reconnect stored byte * 2.048 s, and the inverter stores the
  sent byte + 16 (write c[9] = r[16] - 16); power b*4 W. Reply byte
  (k^1)+8 holds command byte k (pairs swapped). Command byte 6
  ("Freq_cal_offset") is taken as the actual grid frequency 59 + b/32 Hz:
  the inverter recalibrates its reading (reply byte 15, signed 1/32 Hz)
  to match. Resending it from a reply is what moved module 3's
  calibration during the test; never send it except to calibrate.
- Current settings (2021 reading, modules 3-22): OV 259.9/264 V, UV 170 V
  (1/2: VAC_MIN/START_MIN 180.1 V), OF 61.5/64.5 Hz, UF 58.31/55.5 Hz,
  **all trip times 0.1 s**, reconnect 300 s, 760 W, calibration +10/32 Hz,
  grid 6; extended: FREQ-WATT and VAR-CTRL off, V_Norm 230. The grid
  reaches 250 V; natural 0x40 trips seen at ~247 V.
- **Each read (0001 + zeros) or write takes an 800B offline ~5 min**
  (status 8B01, then its 300 s reconnect). Settings unchanged.
- Kit: js/zlg-mi2021.js (window.zlgMi2021; added to misetup index.html by
  zlg-web-port after _mi.js) wraps NEP's proc()/mwrite() for ID 33 on
  grid 1/6: decodes into the form, encodes from the last reply + checked
  fields, refuses out-of-range values, notes rounding, posts enc=2021.
  zlg-admin accepts 0001 writes to IDs 33 only with enc=2021, grid byte 1
  or 6 and byte 6 = 00. mi-report.php decodes them the same way
  (mi_decode_2021; "Encoding" row/column; the separate 2021 columns are
  gone). `zlg-admin --mi-calibrate MODULE OFFSET` (1/32 Hz) restored
  module 3 to +10/32 Hz on the first try (min.dat is local time:
  local_tz()). Verified live: Check of 3/4 through the page; offline: the
  JS encoder reproduces the restore command and the PHP decoder equals
  the JS one. **No write through the page yet; ZLG_MI_WRITES still 0.**
- Closest-possible profile (2026-11-08, local: closest-profile.csv,
  PTO-closest.conf, README there): installed on .239 as the custom
  profile "PTO-closest" (misetup/setting/custom; flag_fw=1, flag_vw=0,
  flag_vc=4, flag_ctrl=1 set the page's switches); choosing it fills
  every field (checked in Firefox). Basic command from the page's encoder,
  same for modules 1 and 3: 0001000000000006be82ffffffff26c070407040302618
  1408140fff0fff018c1003. Volt-var proposal Q1 44 / Q4 -44 (needs the
  utility's OK). Extended (0002) writes go through NEP's mwrite_extend:
  2021 and 2023 encode volt-var, freq-watt, V_Norm and ramp identically
  (they differ in the temperature offset, 3 control flags, watt-PF Q);
  unticked groups are sent as 00 (probably "unchanged", unproven: leave
  Temperature MAX and Control Flag unticked, compare the read-back).
  From the user: Temperature MAX is the inverter's over-temperature
  shutdown in deg C, not a grid value, and the user doesn't use it (stored
  byte 0x32: 70 C by the 2021 offset +20, 90 C by the 2023 page's +40;
  if the 2021 offset applies, the page writes 20 C below what is typed).
  LVRT (control flag bit 0x04) = low-voltage ride-through; no vendor
  documentation on what the toggle does or how it relates to the UV
  settings. Control flag bit 0 is DISABLE GFDI (NEP's page label); the
  inverters came with 01 (ground-fault detection OFF; first described
  here as "GFDI on", corrected 2026-11-09). **Enabled 2026-11-09** (the
  user: the NEC requires a functional, enabled GFDI): see "GFDI enabled"
  below. LVRT off. NEP's
  US custom profiles (Alliant, BCHydro, Connexus, LUMA, MISO, PNM,
  US-120V; all grid 6) set flag_ctrl=4 (LVRT on, GFDI detection on) and use
  288/120 V, which the 800B's 2021 encoding can't hold: they were
  presumably made for inverters that use the 2023 encoding.
  Building it found a bug, fixed: the voltage range check compared the raw
  value, so the printed limits 278.5/161.5 V were refused; it now checks
  the encoded byte (1-255). Written 2026-11-09 (below).
- Deviation permission (2026-11-08): the utility's support gave it by
  phone; the user chose volt-var Q1 44 % / Q4 -44 % and asked Claude to do
  the writes on 2026-11-09 (one inverter, modules 3/4, first; then 1/2 and
  5-22; then ZLG_MI_WRITES=0 and a grid report as the record).
- Rehearsal (2026-11-08, real Advanced page in headless Firefox, network
  stubbed, Check replayed from the baseline): basic command as above for
  modules 3 and 4; extended 0002000000000000c0000b0f15198c12001e2c000005
  7f000909b255000000000000 (VAR-CTRL mode 4, V 95/99/105/109 %, V_Norm
  240, Vref 102, ramp 30, Q1 44, Q2 0, OLRT 5; VOLT-WATT off; FREQ-WATT
  on 0.036/0.036 Hz, 5/5 %, 5 s; temperature and flags 00). NEP bug:
  proc_extend's reconvertvalue() unticks chk_vnorm after each module's
  reply, so a range write sends V_Norm/Ramp only to the first module:
  write extended settings one module at a time. A write with
  ZLG_MI_WRITES=0 is refused before plc_set runs (tested by script).
- **Written 2026-11-09 (all 11 connected inverters, modules 1-22):**
  PTO-closest with V_Norm 245 (the user: 7-month median 245 V; volt-var
  points recalculated to keep the utility's volts: Vref 100 %, V
  93/97/103/107 % = 227.9/237.7/252.4/262.2 V). Extended command
  0002000000000000c000090d13179110001e2c0000057f000909b255000000000000.
  Settings are per inverter (writing module 3 changed module 4): one
  module per pair written, both read back. All 22 identical and as
  intended; calibration bytes unchanged. The extended write's 00s were
  stored literally for the fixed-PF value, watt-PF points and the
  volt-watt control byte (7f sent, 00 stored; off either way), kept for
  temperature, flags and the volt-watt curve. Production back ~7 min
  after each write. ZLG_MI_WRITES=0 again. Grid report 11:55 in
  ~/Working/nep-local/grid-reports/ (module IDs: local only). Inverter
  23/24 (unplugged) not written. Tool: scratchpad write/pto.py (server
  path /nep/advanced/proxy with the page's commands; session only).
- **GFDI enabled 2026-11-09:** the current extended command with control
  flags 80 (section ticked, all bits clear; produced by the real page):
  0002000000000080c000090d13179110001e2c0000057f000909b255000000000000.
  The inverter stores 00 (the 0x80 marker isn't kept). Modules 3/4 first
  (12:00; reconnected 12:07, normal output, error 0), then the other ten
  inverters (12:12-12:16); all 22 read back OK, nothing else changed. All
  producing at 12:23, no error codes (8000 right after setup mode = the
  gateway hasn't read the module yet). Only sending the flag section
  would zero other fields: always send the full extended settings.
  PTO-closest has flag_ctrl=0. Confirmed: enabled, and the array passes
  the start-up check; not tested: tripping on a real fault (an
  electrician's test). The 11:55 grid report predates it; a new one
  (the record after the GFDI change) is planned for the morning of
  2026-11-10 (scheduled in the session only; if it didn't run, run it).
- Extended Set fixes in zlg-mi2021.js (2026-11-09, all models): wraps
  NEP's mwrite_extend. (1) Range writes: the form (ticks, values, radios,
  except ind_1/ind_2/pwd) is saved when Set starts (nam = ind_1, cnt 0)
  and restored before each later module, since proc_extend's
  reconvertvalue() unticks chk_vnorm (and others) from each reply.
  (2) confirm() before writing with V_Norm/Ramp, FREQ-WATT, VOLT-WATT or
  VAR-CTRL unticked (they go out as 00); Cancel sends nothing. Temperature
  MAX and CTRL FLAG aren't listed (kept on 00). Tested in the real page
  with the network stubbed (scratchpad write/rehearse-ext.py): range 3-4
  sends identical commands; Cancel sends nothing. README 7a describes it.
  Deployed on .239 and (once it was back on, 2026-11-09 13:30) on .238;
  both run the same kit code (install scripts identical to the branch).
  The build tree is synced to nep-fw-20230903 on request (git archive
  over it; last 2026-11-11, see below); a CLAUDE.md-only commit after a sync leaves
  just that file behind, which doesn't affect builds.
- Panel 9 (New unit's numbering; one input of inverter 9/10), 2026-11-09:
  low output not caused by the writes: on 11-07 it matched panel 10, on
  11-08 (before any write to it) 0.01-0.02 kW against 0.10-0.17, this
  morning normal again, after 12:10 ~0 kW with DC ~29 V and 0 A while
  panel 10 (same inverter, same settings) has 0.3 A; no error codes
  (only 8000 at night), status 8B05. Panels 9-12 normally give about a
  third of 7/8 (shade or orientation). Suggested to the user: look for
  debris/shade on panel 9, check its DC connectors, swap inputs 9/10 to
  see whether it follows the panel. min.dat fields: 3 kW, 4 DC V, 5 AC V,
  6 A, 7 Hz, 11 status, 12 error; daily history data/<n>/<date>min.dat.gz.
- Utility profile (local only: ~/Working/nep-local/grid-settings/, CFF v2.0
  -> NEP field mapping, names the utility, never commit): can't encode
  OV2 288 V, UV2 120 V, OF1/UF1 300 s, ES_V_LOW 220.08 V; NEP's volt-var
  curve is symmetric (utility Q4 -0.44 with Q1 0 impossible); no
  randomized delay. Open for the user: which profile within the limits,
  a deviation request to the utility. Performance categories (III/B) are
  a classification, not a setting; NEP's ATM certificate
  (201026118GZU-001, in ~/Working/Reference) lists UL 1741 SB,
  IEEE 1547-2018, 1547.1-2020. The user is the installer. The volt-var
  open-loop delay is the first VAR-CTRL row (0-400 s).

## Consumption meter (2026-11-07, 2026-11-09) -- closed

**Closed 2026-11-09 (the user's decision):** no consumption meter with the
NEP system; the EG4 system (GridBOSS CTs on every port, FlexBOSS export
limiting) handles it (see "The microgrid around the NEP inverters").
Don't propose meter work again unless the user brings it up. Cleanup the
same day: the meter entry (module 25, FF000002) removed through the kit's
Modules page path (plc_id.conf backed up in /var/lib/zlg-admin/modules;
24 modules, modcount 24, NEP's software restarted);
/etc/modules-load.d/rs485-ftdi.conf deleted; the user unplugged the
Waveshare adapter and the USB hub (the TL-WN722N back in the USB-A port).
Still as before, harmless: plc.conf meter_address=0x02, and NEP's
gateway-pctrl (= gateway-meter-pwrlmt, recreated nightly) polling the
empty USB-B port. While the dongle was on the hub the router gave the
unit 192.168.1.127 instead of .239; with it back in the USB-A port it is
at .239 again (checked 2026-11-09). The facts below stay for reference.


Acrel AGF-AE-D split-phase meter on the New unit, Modbus address 2,
9600 8N1, proven by a direct read (122/122 V, 60 Hz) through a Waveshare
USB-RS485 adapter (FT232RNL; /dev/ttyUSB0; works only through a USB hub
in the bottom USB-A port; ftdi_sio autoloaded by
/etc/modules-load.d/rs485-ftdi.conf on the unit, not in the kit). NEP's
COMID for it is FF000002 (the last byte is the Modbus address);
plc_id.conf Inverter25 and plc.conf meter_address=0x02 are set. NEP reads
meters only in the Net-Zero personality (engineer.cfg comm_device=3, set
on the LCD's engineering menu, not by hand): gateway-meter-pwrlmt, a
control mode that curtails the inverters to hold export near zero; don't
leave it on in production with a meter that doesn't work. It opens
/dev/ttymxc2 (UART3). The gateway's **USB-B socket is not USB**: it is
UART3's RS-485 port in a USB-B housing (NEP's BDM-NETZ-B meter cable
socket): no 5 V, nothing enumerates; never plug a USB device or a PC
into it. Pinout (A, B, ground, any supply) not known: to be measured
with a plain USB-B plug breakout (not a "USB to RS-485" converter
cable). Open: NEP stored no meter data on 2026-11-07 (bind-mounting
ttyUSB0 over ttymxc2 made the meter answer) because its provisioning
(WN_ConnectType, WN_Aps1-3) isn't set; the user's goal beyond zero export
is still to be discussed. The unit was set back to comm_device=0 (BDM).

2026-11-09, the USB-B (ttymxc2) port tested: two cables (a thin USB-B
pigtail: red pin 1 floating, white pin 2 1.25 V, green pin 3 5.4 V, black
GND; then a passive USB-B to DB9 cable: pin 2 4.8 V, pin 3 0.22 V, pin 5
GND), both polarities, plain and with RTS switched by hand (TIOCSRS485 is
refused: ENOTTY), before and after a full reboot: no reply, and NEP's own
polling (gateway-pctrl is a link to gateway-meter-pwrlmt, recreated at
01:00; it polls ttymxc2 even with comm_device=0, about 3 requests per
20 s) received 0 bytes. The factory device tree configures UART3 the same
way (TX/RX only), and no ZLG/NEP script touches a GPIO, so direction is
switched in hardware. Decisive: with the USB-B cable on the meter's A/B
even the Waveshare got no answer; disconnected, the Waveshare read the
meter at once (address 2, 9600: 122.9/122.5 V, 245.4 V, 59.96 Hz). The
gateway's RS-485 port holds the bus (stuck transmitting): never connect
it to the meter's bus. Test scripts (scratchpad mbtest.py / mbscan.py)
are read-only Modbus requests; testing ttymxc2 needs zlg-pctrl stopped
(it holds the port), ttyUSB0 doesn't. Next: what the user wants from
the meter (monitoring only might be a small reader of the kit's own on
ttyUSB0 rather than NEP's Net-Zero mode and its provisioning).

## The microgrid around the NEP inverters (2026-11-09)

From the user: the NEP micros (9.2 kW AC nameplate) are a small part of
an EG4 system: FlexBOSS21 hybrid inverter (14 kW DC PV; spec sheet 16 kW
AC continuous, 12 kW battery-only), 42.9 kWh DC-coupled batteries (up to
12 kW charge), GridBOSS Model 1 MID (MI-200-2P-HYB) with CTs on every
port. The micros go through a combiner into a GridBOSS smart port set to
AC Couple; the utility feed enters the GridBOSS; the FlexBOSS connects to
it through its own grid port. Minimum household load ~1 kW. Goal: total
export never above 22 kW (worst case without control: 16 + 9.2 - 1 =
24.2 kW). Manuals in ~/Working/Reference (FlexBOSS-21-Manual.pdf, GridBOSS
user manual v1.0, both spec sheets, AC-Coupling-Guide-18kPV-12kPV.pdf).
- FlexBOSS manual 15.1: "Export limiting from all sources (PEL)", Max
  export to Grid (kW), a UL 1741 PCS/CRD function; with a GridBOSS the
  FlexBOSS's own CTs aren't used (GridBOSS measures all ports).
- GridBOSS manual (AC Couple): on-grid, the AC-couple relay is closed only
  while the FlexBOSS's "Export to Grid" is enabled; off-grid, it opens by
  SOC/voltage/time or when the inverters get too much AC-coupled power.
  On/off only.
- AC Coupling Guide (18kPV/12kPV, which share core firmware with the
  FlexBOSS): AC-coupled inverter on the Gen port, hybrid presents a 240 V
  reference between AC Couple start/end SOC (98/100 %); "the EG4 inverter
  does not dictate the amount of power coming from your AC coupled
  inverter(s)"; export must be enabled (at least 1 kW). No mention of
  frequency shifting in any of the EG4 documents.
- Explained to the user: on-grid the utility holds voltage and frequency,
  so nothing the FlexBOSS does can drive the micros' volt-watt or
  frequency-watt; islanded, the frequency the FlexBOSS forms is the whole
  GridBOSS bus's (relay closed), so shifting would reach the micros, but
  the firmware isn't documented to do it. With the micros' settings,
  frequency-watt (0.036 Hz, 5 %) would cut only ~38 % before OF1
  (61.19 Hz, 204.7 s) and trip at 62 Hz. Volt-watt stays off (the
  utility's profile). Suggested: test whether PEL counts the AC-coupled
  port (low max export, batteries full, midday; watch the grid-port
  power); if it doesn't, 22 - 9.2 = 12.8 kW; ask EG4 about frequency
  shifting and PEL. Proportional on-grid curtailment of the micros would
  need NEP's meter-driven mode (see "Consumption meter"); writing their
  power limit restarts them (~5 min), so not for live control.

## Production moved to the New unit (2026-11-06)

The user put the New unit (firmware 20230903, NEP-yyyyy, 192.168.1.239)
into production that evening, replacing the Old one; no readings until
the inverters wake in the morning. Checked read-only after its boot: the
gateway programs, web (port 80) and cron running, zlg-mqtt skipped
(local-only), plc_id.conf lists the same 24 modules (0x33xxxxxx ...
0x33xxxxxx), comm_device=0, plc_module=1, /dev/ttymxc1, utcoffset -18000,
local weather.
Live readings confirmed on 2026-11-07 (07:44): 22 modules producing,
the gateway's total (0_status "now") is their sum. The Old unit
(192.168.1.183, NEP-xxxxx) is now free for tests (e.g. the ttymxc1
logging pass-through or the plc_set -m scan); its misetup must still
never write inverter settings. Since 2026-11-07 it is on the bench booted
from its factory NAND system (firmware 20210303, kernel 4.1.15, hostname
Gateway) at 192.168.1.241, user root; no inverters attached.

Old unit upgraded (2026-11-08, by the user, forced from NEP's factory
system): it runs firmware **20230903** (minor 4; New: minor 23) on its
NAND system, kernel 4.1.15. gateway-plc, plc_set and the MI Setup files
(proxy.js, _mi.js, common.js, index.html, proxy.cgi) are byte-identical to
the New unit's; same 39 profiles + 8 custom, version 3.09. engineer.cfg
kept (comm_device=0, plc_module=1). The user cleared plc_id.conf before
the upgrade (no inverters). Being NEP's own system it is cloud-connected
(MQTT to NEP's broker on 8883, my_nsync, critical_alert). The "never write
with the Old unit's misetup" rule was about its 20210303 page; the 2021
page's problems stay true in general. The user plans to shut it down and
keep it as the emergency reserve for the New unit. For a swap:
- The inverters' grid settings live in the inverters: after the
  2026-11-09 writes a replacement gateway only reads them.
- New's plc_id.conf, plc_phase.conf, engineer.cfg and plc.conf are copied
  to ~/Working/nep-local/new-unit-reserve-20261108/ (module IDs: never
  commit).
- Unknown: whether the inverters answer another gateway's PLC network
  (gateway-plc sets a network password and address on the modem at start;
  the MI Setup password is per gateway, from its serial number). Not
  testable without a swap.
- The kit on SD for it would come from nep-fw-20230903 (nep_fw_check);
  a prepared spare card makes the swap a card change.
- Done the same evening: a fresh SD card from the kit (build tree
  ~/Working/m6g2c-trixie synced to nep-fw-20230903 8c03fa2, kernel stage
  by Claude, rootfs + image + tools/write-sdcard.sh by the user; image has
  both Wi-Fi drivers). The Old unit boots it at **192.168.1.238** (user
  debian, password given per session; TL-WN823N), hostname NEP-xxxxx again
  (from its serial). Set up per README 7/7a: /etc/default/zlg copied from
  the New unit before the first start (ZLG_LOCAL_ONLY=1, weather location;
  the kit's default is 0), zlg-import (firmware check passed), zlg.target,
  install-web.sh, --switch (port 80), MI password from its serial. No
  outside connections; zlg-mqtt skipped; plc_id.conf empty. It's the
  reserve; the user plans to shut it down. (That card was rewritten with
  the 2026-11-11 image and is not set up yet: see below.) Before the card was rewritten
  the user saved its old /srv/zlg (NEP firmware 20210303 copy) as
  ~/Working/nep-local/old-sd-srv-zlg-20210303.tgz (root-owned; local only).
- Two kit bugs found on that card, fixed: install.sh copied nep-firmware(.sh)
  onto itself when run from /usr/local/share/zlg (README 7's command), so
  set -e stopped it before the services; install-web.sh run from
  /usr/local/share/zlg/web did rm -rf of its own folder before copying.
  Both now skip the copy when run from the installed location (verified on
  .238). The code came after the 2026-11-05 image, so no install from an
  image's copy had run it before.
- Build tree ~/Working/m6g2c-trixie synced to nep-fw-20230903 on
  2026-11-09, and again on 2026-11-11 at ec21032 (git archive over it;
  local.env, out/, work/ and board-files/zlg/web/deps kept; it never had
  a zlg-time.so, which the rootfs stage compiles). Its local.env (and the
  checkout's, both git-ignored) set NTP_SERVERS=192.168.1.1.
- Fresh image 2026-11-11 00:05 (the user ran `sudo ./build.sh rootfs`
  and `image`; U-Boot from 11-05 and the kernel from 11-08 reused, both
  unchanged since): out/m6g2c-debian-trixie-armhf.img(.xz, .sha256 OK).
  The host (Ubuntu 26.04.1) needed qemu-user-binfmt for the rootfs
  stage's emulated chroot (the user installed it): 26.04 has no
  qemu-user-static, and qemu-user-binfmt Breaks it. README section 1 now
  gives the 26.04 variant (qemu-user qemu-user-binfmt); 03-rootfs.sh's
  error messages name both. Checked without root (partitions extracted, read
  with debugfs): local-ntp.conf (NTP=192.168.1.1, FallbackNTP=),
  nep-firmware 20230903, hostname m6g2c, ten weather/Weather-page/admin
  files byte-identical to the branch, the Wi-Fi passphrase nowhere in
  plain text (wpa conf holds the derived psk). It carries the install
  script fixes and both Wi-Fi drivers.
- Written 2026-11-11 over the reserve's card (the user's choice; TS4 card
  reader, /dev/sdb on the workstation, 29.1 GB) by the user with
  tools/write-sdcard.sh, which verified it; afterwards the card showed the
  image's layout (rootfs 1.9 GB, grows at first boot). The card is a fresh
  system again (hostname m6g2c, debian/debian, forced password change):
  the reserve's earlier setup on it (copied /etc/default/zlg, zlg-import,
  install-web.sh --switch, MI password) is gone. **Not set up yet; the
  user chose to do it later**, with the Old unit booted from the card
  (it may get a new address; .238 before): copy /etc/default/zlg from the
  New unit first (local-only, weewx source), then README 7/7a as on
  2026-11-08. Until then the reserve isn't a ready drop-in for the New
  unit.

Wi-Fi at the New unit's production spot (2026-11-06, log read only): the
link is weak (-64 to -68 dBm, rx bitrate 2 Mbit/s, repeated
CTRL-EVENT-BEACON-LOSS; the APs also dropped it with reason=34 in the
15:35-19:10 boot; no problems at its earlier spot). After a beacon-loss
disconnect the RTL8192EU (rtl8xxxu) can't authenticate with any of the
user's four access points ("authentication ... timed out") until the dongle
is unplugged and replugged; the user did that twice (20:12, 20:18). Power
save is off. Other boot warnings are harmless (unclean journal after the
move, mi200e -ENXIO, iwconfig wext, networkd "Could not set hostname").
Options given: Ethernet (eth0 is configured, cable unplugged), a USB
extension or a dongle with an antenna, or a kit service that resets the
dongle when it can't reconnect. The reset service was not wanted.

Module IDs and panel numbers: each inverter reports two module IDs (M_ID
on the display), identical except the last hex digit, which is the
inverter's input port (0 or 1). Panel numbers follow plc_id.conf's order
and differ per unit: the unplugged inverter is panels 9/10 on the Old
unit and 23/24 on the New unit. Within a pair the order isn't always
port 0 first (the New unit's 1/2, 3/4, 5/6 are port 1, port 0). Refer to
modules by M_ID; keep the IDs themselves out of the repository.

## TL-WN722N (AR9271) on the New unit (2026-11-07)

The New unit now uses a TP-Link TL-WN722N (v1: Atheros AR9271, 0cf3:9271,
external antenna) instead of the TL-WN823N. Kit changes: m6g2c.config
enables CONFIG_WLAN_VENDOR_ATH + CONFIG_ATH9K_HTC=m, with ATH9K and ATH10K
off (imx_v6_v7_defconfig turns ath10k on once the vendor menu is on);
ATH9K_HTC selects MAC80211_LEDS, so mac80211.ko changes too (built-in
code doesn't; only the embedded /proc/config.gz). 03-rootfs.sh installs
firmware-ath9k-htc (Debian main, open-source htc_9271-1.4.0.fw), not
firmware-atheros. The fragment check passed (196 settings).
Same spot, same morning: TL-WN823N -56 to -64 dBm, rx 2-6.5 Mbit/s, ping
avg 35-37 ms, 28 beacon losses overnight; TL-WN722N -51 to -54 dBm, rx/tx
72.2 Mbit/s (MCS 7, its maximum), ping avg 16 ms, 0 beacon losses in the
first minutes. The router kept 192.168.1.239 for the new MAC. The AR9271's
EEPROM says CN; the AP's country IE (US) takes over. README 5a recommends
it (see "README" above); a longer check of beacon losses is still useful.
On the board only the wireless modules were replaced (cfg80211, mac80211,
drivers/net/wireless from work/kernel-install; kernel unchanged, still
config without ath9k in /proc/config.gz); the old ones' backup
(/root/modules-backup-20261107) was deleted on 2026-11-08. The next SD image carries
both. Both dongles work on the new modules; the TL-WN823N is the spare.
Lessons: reloading the Wi-Fi modules needs `systemctl restart
wpa_supplicant@wlan0` afterwards (the old process keeps a stale nl80211
handle: CTRL-EVENT-SCAN-FAILED ret=-2, never connects; a USB replug
restarts it by itself); /tmp is cleared at boot; work/linux-* was
root-owned after `sudo ./build.sh all` (the user chowned it back).
Tell the user up front which physical steps (dongle swaps) are theirs and
when, before anything that takes the board off the network.

## Settings pages: Wi-Fi, Modules, Advanced (2026-11-08)

The user's plan (Claude Docs "NEP Modernization - Gateway Config Pages"):
port NEP's separate config pages into the menu after Weather. Done and
tested on the New unit (.239); README 7a "Settings pages" documents them.
- NEP's originals (identical in both firmwares except misetup):
  /wifi (own password, default "gateway", MD5 in vtwifi/wlan.pwd; edits
  vtwifi/wpa.conf, which Debian ignores), /module (singular; no login;
  plc_id.conf + plc_phase.conf), /misetup. The kit serves none of them;
  lighttpd.conf redirects (301) /wifi, /module(s), /misetup (and anything
  under them) to /nep/wifi, /nep/modules, /nep/advanced.
- board-files/zlg/web/admin/zlg-admin: root helper (PHP CLI) behind
  zlg-admin.socket (/run/zlg/admin.sock = /m6g2c/run/admin.sock in the
  chroot, group www-data, Accept=yes -> zlg-admin@.service, one JSON line
  each way). It checks every request itself: settings password
  (password_hash in /var/lib/zlg-admin/password; missing = "gateway"),
  tokens (sha256, 2 h idle, /run/zlg-admin), 5 failures / 5 min.
  CI3 pages (web/app: Access, Wifi, Modules, Advanced controllers,
  Zlg_admin library with per-session CSRF token, views/zlg) are copied in
  by zlg-web-port after NEP's code; menu entries + lang keys too.
  NEP's views leave one <div> open (#modindex_box) that footer_view closes
  ("end of main content") before #main_container: the kit's pages open
  <div class="zlg-main"> in views/zlg/account.php for that (#main_container
  and #modindex_box have fixed heights, 400/620 px, so not reused).
- Wi-Fi: writes /etc/wpa_supplicant/wpa_supplicant-wlan0.conf (WPA2: derived
  psk only) and /etc/systemd/network/25-wireless.network, via a transient
  systemd-run job; 90 s connect test (wpa_state COMPLETED, IPv4, default
  route, router answers ping or has a resolved ARP entry), else restore and
  retry; the rollback's log line says which step failed. 2026-11-21: the
  user's new IoT network connected and served the page, but the
  ping-only test rolled it back twice (confirmed by the user: that
  network blocks ICMP by default, 9 pings to the router, 0 answers) to an
  SSID that no longer exists (the ARP fallback came from that). Installed
  on the New unit by the user the same day (/usr/local/sbin/zlg-admin =
  the repo's); the next save of that network was confirmed at 11:42
  ("connected as 10.20.60.13", router 10.20.60.1 in ARP). The New unit
  is now at 10.20.60.13 on that network (no longer 192.168.1.239). Pending marker
  /var/lib/zlg-admin/wifi-pending + zlg-wifi-guard.service (sysinit, before
  wpa_supplicant) undo an unconfirmed change at boot. wpa_cli and iw are in
  /usr/sbin (not in the debian user's PATH). Tested 2026-11-08: unchanged
  save ~10 s; wrong passphrase rolled back after ~100 s; guard run by hand.
- Modules: backups in /var/lib/zlg-admin/modules (last 10); after a save
  zlg-admin touches /run/zlg/restart (zlg-restart.path -> zlg.target), which
  clears the web sessions (CI session files are in the chroot's /tmp) and
  NEP's ginit.sh deletes the *_status files until gdata.sh's next run (up to
  4 min). End-to-end tested (module 25 FF000002 -> FF000003 -> back; file
  byte-identical). ZLG_ADMIN_GW=<dir> (root CLI only) points modules.* at a
  test copy without restarting.
- Advanced = NEP's 20230903 misetup HTML/JS, built by zlg-web-port into
  /srv/zlg/www/misetup-ui (jQuery 3 + Migrate, blockUI 2.70, Bootstrap
  3.3.7 kept; js/proxy.js and common.js are symlinks to orig/ resolved via
  the chroot prefix); index.html becomes views/zlg/misetup_ui.php (base
  href, CSRF ajaxSetup, hidden pwd field, container-fluid) shown in an
  iframe. URLs: proxy.cgi -> /nep/advanced/proxy (GET init; POST mod
  1 read, 2 write, 3 find, 4 setup, 5 leave (NEP's "Reboot Gateway", label
  changed, also in files()' language), 6 IDs), get_file.php -> files,
  get_setting.php -> setting, save_as_custom_conf.php -> savecustom,
  set_para_profile.php -> setprofile. Replies are text/plain (NEP evals).
  Read = 0001/0002 + 64 zero hex digits (any other payload is a write).
  Setup mode = systemctl stop zlg-plc + transient zlg-mi-resume-*.timer
  (600 s, re-armed per request); killing gateway-plc alone doesn't work on
  Debian (Restart=always, 10 s). NEP's page needs Setup Mode before Check.
  PLC password: /var/lib/zlg-admin/mi-password (zlg-admin
  --set-mi-password; set on the New unit). Writes: login + ZLG_MI_WRITES=1
  (zlg.default: 0; not set on the board) + gateway.cfg major >= 20230903;
  logged. Never enabled or tested yet. Other misetup versions (20210303 has
  getfile.php/get_content.php) are skipped by the port; tested with the Old
  unit's copy.
- Grid report (Advanced page, 2026-11-08): web/admin/mi-report.php
  (installed with the web files, required by zlg-admin --mi-report-job,
  a systemd-run job; ops mi.report_start/status/get; start and download
  need the settings login, the user's decision; status is open).
  Nominal frequency (the limits are offsets from it; NEP's page asks for
  it): the inverters' measured Hz, column 7 of data/<n>/min.dat (date,
  time, kW, DC V, AC V, AC A, Hz, ...; local time), rounded to 50/60, if
  under a day old; else by grid code (5,8,12-15,17: 50; 6,7,16: 60); else
  offsets "(Hz from nominal)". No selector, the user's decision. An
  all-zero reply is a final no-answer (no retries, no extended read):
  130 s for 25 modules.
  PHP port of proc()/proc_extend() (tables extracted from proxy.js by
  script); checked against NEP's JS in Firefox on the baseline replies:
  22 modules, 1034 fields, 0 differences (pwr/fref exist only in NEP's
  debug mode, not compared). Output /run/zlg-admin/mi-report.tgz (CSV +
  hand-written Courier PDF, landscape Letter). While it runs, MI Setup's
  setup/leave/read/write are refused. 800B inverters on grid 1/6 are
  decoded in the 2021 encoding (see "800B 2021 encoding" below), others
  as NEP's 2023 page. Live runs: 22 of 25 answered (23/24 no answer, 25 meter
  skipped); gateway-plc restarted after. Reports contain module
  IDs: never commit one.
- Browser checks: headless Firefox via /snap/bin/geckodriver and a small
  WebDriver client (urllib), screenshots; sshpass is installed on the
  workstation.

## Home Assistant over MQTT: nep-mqtt (2026-11-15)

board-files/zlg/ha-mqtt/ (README 7b): nep-mqtt (Python 3, paho-mqtt 2.x),
nep-mqtt.service (DynamicUser, settings via LoadCredential), nep-mqtt.conf
(-> /etc/nep-mqtt.conf, 600), install.sh. Optional; not enabled by the
image or by zlg/install.sh.
- The user asked whether NEP's gateway-mqtt-nep-US/-EU could be pointed at
  Home Assistant. Answer: no, don't. /root/Gateway/mqtt is root-only and
  wasn't inspected; from ZLG's boot script they are two builds of one
  client (MQTT_EU in engineer.cfg picks the link), libpaho-mqtt3as + cJSON,
  NEP's cloud link. nep-mqtt reads the web interface instead.
- Source: /nep/realdata/mod/N (realdata.php reads gateway-plc's shared
  memory, keys 1234 and 4321). N=0 system, 1-24 modules. Units, checked
  against live values (P = V x I, static/local/N_status): "today" =
  lifetime Wh, "total" = today's Wh (swapped), power/peak mW, AC_voltage
  0.1 V, DC_voltage 0.01 V, AC_current 0.01 A, AC_frequency 0.01 Hz.
  Temperature /10 as deg C is a guess (about 12 with 9 outside, pairs of a
  dual inverter equal); temperature_divisor changes it. status 0x8000
  (module=1000) = no current data; mod 0 always has it. "time" is the
  shifted clock (zlg-time), not used.
- A poll of 25 pages takes about 4 s wall on the board; interval 60 s.
- Running on the New unit (.239) since 2026-11-15, installed from the same
  files: broker = Home Assistant's Mosquitto add-on at
  homeassistant.home.arpa (192.168.1.198:1883), an HA user for the gateway
  (credentials only in /etc/nep-mqtt.conf on the board). Since 2026-11-21
  (gateway moved to the IoT network, 10.20.60.13): broker ha.home.arpa
  (10.20.60.10, router DNS; the bare name "ha" answers only over LLMNR,
  which glibc doesn't use here), set by the user on the Configure page;
  connected 11:50, publishing 24 inverters. The restart's old process
  exited 1 (publishing "offline" while disconnected raised in paho);
  fixed in the repo, installed by the user 11:53 (clean stop and
  reconnect; the not-connected path itself not exercised). HA checked at
  12:04: 25 devices, 272 entities, gateway Power = sum of the 22
  inverters (counter-based, filled in ~10 min after the restart).
- Same day, after the move: zlg-chroot copied the host's resolv.conf at
  its start (11:27, before Wi-Fi had DNS: no nameserver), so zlg-weather
  failed ("Temporary failure in name resolution") while the host resolved
  weather.home.arpa (10.20.60.12). zlg-chroot now copies resolved's
  stub-resolv.conf (127.0.0.53; answers inside the chroot, verified)
  instead; README 7 "Moving the gateway to another network" covers the
  move (outbound only: broker, weewx, NTP; FQDNs; DHCP NTP overrides
  local-ntp.conf, as seen: timesyncd on 10.20.60.1 with NTP=192.168.1.1
  in the drop-in). The new zlg-chroot isn't installed on the board yet;
  the user copied stub-resolv.conf over /srv/zlg/etc/resolv.conf by hand
  (no restart) and the 12:12 weather fetch succeeded. The user also set
  local-ntp.conf to NTP=10.20.60.1 (synced) and Claude set NTP_SERVERS=
  10.20.60.1 in both local.env files. The build tree's local.env names the
  new Wi-Fi network (passphrase entered by the user; its derived psk's
  sha256 matched the board's wpa conf, compared by hash only). The user has
  checked only the connection to HA (2026-11-16: entities and the Energy
  dashboard aren't set up yet; a separate, larger task of the user's). The board's installed copy came
  from ~/nep-ha-mqtt there, not /usr/local/share/zlg/ha-mqtt (the card's
  image predates it).
- Modules 23 and 24 are unplugged on purpose (future expansion): "not
  reporting" there is expected.
- Topics and unique IDs contain the gateway serial (read from
  /root/Gateway/sn at run time); keep examples in docs as <gateway serial>.

### Power from the energy counters (2026-11-15)

The user saw 3.7 kW at 15:15 while expecting < 750 W. The EG4 GridBOSS's
AC-couple port read ~600 W and 11.2 kWh for the day; the gateway's energy
counters ~650 W (rise over 15 min) and 11.4 kWh: **counters right, NEP's
power figure (and AC current, = P/V) wrong.** Pattern on every day since
11-10 (11-09 13:00 still agreed): reported power low in the morning, 2-6x
high in the afternoon; no fixed lag fits. After gateway-plc restarted
(15:34, after someone's MI Setup Mode session at 15:23-15:26 stopped
zlg-plc for 10 idle minutes) the figure was plausible again (~580 W). Lead,
not proven: min.dat column 10 (after the day's kWh) is 1 after each
gateway-plc start and is multiplied by 0.9 per refresh down to 0 (0 by
~09:00 after the 01:00 restart), like a smoothing weight; but the figure
still moves after it reaches 0. NEP's binary is closed source: not fixed
there; NEP's web pages still show it.
- nep-mqtt: power per inverter = lifetime counter rise between counter
  changes (the first sample is only a start point: needs two real
  changes, or a window: then from the first sample, for slow counters
  such as 1 Wh per 6-9 min near sunset), start point = the last change at least power_window (600 s)
  old; no change for STALE 300 s -> measured up to now; none for a window
  -> 0. System power = sum of the inverters' (offline ones count 0):
  the system's own lifetime counter refills inverter by inverter after a
  gateway-plc restart (seen: +210 Wh in a minute -> 5.8 kW). AC current =
  power / AC voltage. Peak today = max of these since midnight or start.
  NEP's figure: diagnostic sensor reported_power ("Power (inverter
  reading)"). Tested with synthetic counters (steady, 3-min steps at three
  offsets, 6.7/10/15/30 W, stop, night, counter glitch) and live on .239
  (15:49-16:02: system counter +66 Wh in 12.6 min = ~314 W while the
  freshly restarted reported figure said 485-550 W; per inverter ~10 W vs
  ~22 W reported; no GridBOSS reading for that window).
- Installed on .239 at 16:05 (the user ran ha-mqtt/install.sh). At ~16:10
  the GridBOSS read 0 W (dusk) while NEP's figure still said ~460 W.
  Compared in good light on 2026-11-16 (see "Web sessions filled the
  chroot's /tmp"): the counters agree with the GridBOSS, NEP's figure
  doesn't. HA's sensors weren't compared (HA not set up for reporting).
  Dusk run 16:05-16:18 (GridBOSS 0 W per the user): counter-based system
  power 332 then 277 W while inverters 1 and 14 read 0 W; the system
  counter still rose 37 Wh in 12 min. Likely the counters catching up
  after the 15:34 gateway-plc restart (they lagged, then step up), so
  counter-based power reads high for a while after a restart. The
  morning check (no restart since 01:00 except at night) is the real test.
  The GridBOSS updates every 4 minutes (the user): expect a small
  discrepancy at any single moment; compare over several readings.
- After gateway-plc restarts, the per-inverter counters lag for a while
  and then catch up the gap in steps (system 11.482 -> 11.76 kWh in three
  minutes): averaged over the window that's the right energy.

### Web sessions filled the chroot's /tmp (2026-11-16)

The dashboard showed every module offline at 07:45: /srv/zlg/tmp (tmpfs,
32 MB) was full with ~10,000 CodeIgniter session files in zlg-web-sess,
so gdata.sh's status files stopped at 06:28 ("sh: write error: No space
left on device" from zlg-chroot every 4 min); min.dat and gateway-plc
were unaffected. Cause: nep-mqtt fetched 25 pages a minute without a
cookie (a new session each), and Debian's PHP never collects sessions
(session.gc_probability 0; Debian's sessionclean covers only
/var/lib/php/sessions). The tmpfs is emptied at the 01:00 restart and
filled in ~5.5 h. Fix: nep-mqtt keeps a cookie jar (one session; tested
against a stub server: 25 requests, one Set-Cookie); php-fpm.conf sets
session.gc_probability 1 / gc_divisor 100 / gc_maxlifetime 7200
(= sess_expiration; CI3's files driver deletes its zlg_session* files
older than that). `php-fpm8.4 -t` on .239 passed with the new conf.
Usage of /srv/zlg/tmp is readable without root (df), the folder isn't.

Power at 07:38-07:48 the same morning (min.dat, no sessions): system
day-energy rise 1.25 kW over 10 min (1.08 kW over 4), GridBOSS ~1.3 kW
(the user), NEP's power figure 0.39 kW (low, the morning pattern).
07:48-07:58 (clear sky): 0.447 -> 0.706 kWh = 1.55 kW (1.64 kW over the
last 4 min), GridBOSS 1.6 kW, NEP's figure 0.55 kW. Counter-based power
(what nep-mqtt publishes) is right within a few %; settled.

### Configure page (2026-11-15)

The user's request: the Wi-Fi page also configures Home Assistant; menu
"Wi-Fi" -> "Configure" (lang_navi_Configure; English Configure, Japanese
設定, Chinese 设置; zlg-web-port's menu entry and language lines), the URL stays
/nep/wifi (bookmarks, lighttpd's /wifi redirect). Fields: user name, password,
URL, port, prefilled nep / http://homeassistant.local / 1883 (the user's
choices) until set up; login needed for changes as for Wi-Fi; instructions
for adding a dedicated HA user on the page.
- zlg-admin: ha.get (no password returned, password_set instead; service
  state; last journal line) and ha.set (need_token; MQTT 3.1.1 CONNECT probe
  before saving: CONNACK 4/5 -> wrong login; writes [mqtt] in
  /etc/nep-mqtt.conf in place, 600; enable + restart; enabled=0 -> disable
  --now). The template /usr/local/share/zlg/ha-mqtt/nep-mqtt.conf is the base
  when no conf exists; its password CHANGE-ME counts as not set.
- host is stored as typed (a URL is allowed); nep-mqtt's broker_host() uses
  the host name only.
- The gateway can't resolve homeassistant.local: systemd-resolved has -mDNS
  (LLMNR only). The probe reports it and points to the IP address. Turning
  on mDNS (resolved + networkd MulticastDNS) was not done.
- HA's Mosquitto add-on also listens on 1884 (websockets): a probe there
  says "not an MQTT broker".
- Tested 2026-11-15 on .239 without root: php -l, ha_url/ha_conf_set/
  ha_conf_get against scratch files, configparser reading the result
  (password with # % = and a space), probes (.local, unknown name, closed
  port, port 80, wrong login -> CONNACK refusal; this was one failed login
  in HA's log), the view rendered with sample data for four states.
- Installed on .239 the same day (staged copy in ~debian/zlg-update with
  the board's deps/ and ../nep-firmware{,.sh}, which install-web.sh needs;
  the user ran install-web.sh and ha-mqtt/install.sh). Live: menu shows
  Configure, the section shows the running link, ha_save without login ->
  "please log in first", bad csrf -> "the page had expired". The user
  logged in and saved (password kept): probe passed, conf rewritten (600),
  nep-mqtt restarted, connected and publishing again within a minute.
- The board's /usr/local/share/zlg/web had an older install-web.sh (no
  in-place check, `rm -rf $SHARE` then copy): updating from a copy needs
  deps/ in that copy, or the web libraries are lost.

## Workstation rebuilt after a disk failure (2026-11-14)

The user's disk failed. This checkout is a fresh clone (2026-11-15), so it
is safe to push from. gh is installed and logged in again (chill633, SSH);
git pushes by SSH key. SSH to .239 is by key (debian); sudo there still
needs the password, so the user runs root steps.

**Lost with the disk (the user, 2026-11-15; to be recreated at some
point):** every local-only file this document mentions elsewhere as being
in ~/Working:
- NEP-BDG-256-security-report.md, the vendor security report. Its findings
  are in no committed file by design, so it has to be redone from the
  gateway's software (/srv/zlg on the boards). ~/Working/testing.txt, a
  note of the user's for it, survived; it stays local.
- nep-modern-gateway-backup-20261107.git, the pre-rewrite history. Gone for
  good, which doesn't matter for the work.
- zlg-nep.tar.gz, NEP's web bundle from the Old unit. **Rebuilt
  2026-11-15** in ~/Working from the New unit's /srv/zlg/root/Gateway/nep
  (firmware 20230903.23; the Old unit at .183 was offline): 382 files,
  checksums matched the board. Not pristine: index.php is index.php.bak
  (NEP's boot script), views/*.php and realdata.php carry zlg-chroot's
  time edits, static/local/ (live status files) left out. NEP-BUNDLE.txt
  inside says so. A pristine copy needs the NAND (sudo).
- m6g2c-trixie/, the build tree: **recreated 2026-11-15** from c320ef7
  (git archive + local.env + web deps). The workstation is now Ubuntu
  26.10 (gcc 15.3, OpenSSL 4.0.3); the user installed README 1's packages
  (qemu-user + qemu-user-binfmt). U-Boot 2024.01's host tools didn't link
  on OpenSSL 4 (no ENGINE API; OPENSSL_NO_ENGINE is defined):
  CONFIG_TOOLS_LIBCRYPTO=n doesn't help (kwbimage and image-host still
  need libcrypto in 2024.01), so 01-uboot.sh now inserts ENGINE_* stand-in
  macros into lib/rsa/rsa-sign.c under #ifdef OPENSSL_NO_ENGINE. uboot and
  kernel stages built by Claude (SPL 31744 bytes; 6.12.115-m6g2c-dirty,
  196 fragment settings, ath9k_htc + rtl8xxxu); Linux 6.12's tools needed
  no fix. rootfs + image (sudo) are the user's. local.env: NTP_SERVERS
  added; the user filled in the Wi-Fi lines in the build tree's copy
  before the rootfs stage (the checkout's copy still has them empty).
  Image built 2026-11-15 16:05 (the counter-based nep-mqtt copied into
  work/rootfs-trixie by the user before the image stage); checked without
  root: SPL/U-Boot offsets, today's zImage, trixie, local-ntp.conf,
  nep-firmware 20230903, Configure page + 1.10 footer, deps, zlg-time.so
  (67 KB: new linker padding, same exports), wpa conf 600 with a derived
  psk and no plain passphrase. **Written to a card by the user and booted
  on the non-production gateway (the reserve); the user is satisfied with
  it.** The user's decision: that card stays as it is, without the
  gateway setup (README 7/7a), as a test system and emergency spare; it
  won't go into production. Don't propose setting it up unless asked.
- **Spare's card rewritten 2026-11-30** (the user's request: a fresh card
  for the spare gateway with the current network): build tree synced to
  27860a3 (only zlg-chroot, zlg-admin, nep-mqtt, php-fpm.conf had
  changed); U-Boot and kernel from 11-15 reused; rootfs + image by the
  user (image 12:08). Checked without root: sha256/xz OK, SPL/U-Boot
  offsets, zImage + DTB = build, Debian 13, 6.12.115, hostname m6g2c,
  wpa conf 600 for the IoT network (WPA-PSK; psk hash = the New unit's),
  passphrase in neither partition, local-ntp.conf NTP=10.20.60.1,
  /usr/local/share/zlg = the tree (+ zlg-time.so). Written by the user
  with tools/write-sdcard.sh to /dev/sdb (TS4 reader, 29.1 GB); the card
  then showed the image's layout (PARTUUID 4d364732, rootfs 1.9 GB, grows
  at first boot). Booted the same day in the spare (the Old unit) at
  **10.20.60.136** on the IoT network; the LCD showed the console because
  a fresh card has no gateway setup. Set up the same day at the user's
  request (SSH key copied by the user; root steps by the user):
  /etc/default/zlg copied from the New unit first (local-only, weewx,
  port 80, MI writes 0), time zone, install.sh, zlg-import (firmware check
  passed; hostname NEP-xxxxx), zlg.target, install-web.sh + --switch,
  --set-mi-password. Checked: zlg-hmi/plc/pctrl/cron/web/web-fpm/admin
  running, nothing failed, zlg-mqtt skipped, no outside connections,
  every page 200 (/wifi, /misetup redirect), footer 1.10-chill633,
  weather fetched 12:32 (before install-web.sh it was skipped: the
  weather setup needs the PHP 8.4 wrapper). nep-mqtt not installed on
  the spare (7b, optional). plc_id.conf empty, so no inverter traffic.
- **Fresh OS on a new SSD (2026-11-15 evening):** Ubuntu 26.10 again;
  ~/Working, including the build tree, survived. The user installed README
  1's packages (19 were missing, qemu-user + qemu-user-binfmt in place of
  qemu-user-static); nothing else was needed (fetch-deps.sh not rerun:
  deps/ intact). uboot and kernel stages rebuilt by Claude without errors
  (SPL 31744 bytes; 6.12.115-m6g2c-dirty, all 196 fragment settings, 87
  modules incl. ath9k_htc + rtl8xxxu); rootfs (reusing work/rootfs-trixie)
  and image by the user. Image 20:05 (out/m6g2c-debian-trixie-armhf.img
  (.xz)), checked without root: both sha256 OK, xz -t OK; p1 boot from
  sector 8192 (128 MiB), p2 root; SPL at 1 KiB and U-Boot at 69 KiB
  byte-identical to out/; zImage and DTB identical to the build;
  extlinux root=PARTUUID=4d364732-02 ro; Debian 13.7, hostname m6g2c;
  local-ntp.conf (NTP=192.168.1.1, FallbackNTP=); ath9k_htc firmware;
  /usr/local/share/zlg identical to the build tree (= checkout a4c643f:
  nep-firmware 20230903, Configure page, 1.10 footer, ha-mqtt) plus the
  stage's zlg-time.so (six exports, no NEEDED); wpa conf 600 with a
  derived psk, the passphrase nowhere in either partition. Boot-partition
  files are owned by uid 1000, mode 775 (copied as-is from
  work/kernel-install; harmless). Not written to a card or booted yet.
- zlg-migrate.tar.gz: **rebuilt 2026-11-15** in ~/Working from d666180
  (Configure page included): fetch-deps.sh (deps/ identical to the
  board's), zlg-time.so built with Ubuntu's gcc-arm-linux-gnueabihf 15.3
  (now installed here; same six exports as the board's 2026-11-06 build,
  no NEEDED entries, bytes differ by compiler).
- The session scratch folders and anything else outside the repository.
Where other sections say these files exist, this section wins. A backup
snapshot of an early version of this kit (m6g2c-buster, 2026-11-04) was
deleted on 2026-11-15, superseded by this repository.

**Workstation test tools (2026-11-21, installed by the user):** php-cli
8.5.9 + php-mbstring, php-xml, php-cgi (Ubuntu 26.10 has 8.5; the board
runs Debian's 8.4: lint and run here, the qemu + Debian armhf 8.4 method
above for exact 8.4 behaviour; ctype/json/tokenizer/iconv/shmop/openssl
come with php8.5-common); shellcheck 0.11.0; python3-paho-mqtt 2.1.0,
mosquitto + mosquitto-clients (service disabled: start a broker by hand
for nep-mqtt tests, don't use the user's HA); Firefox snap with
/snap/bin/geckodriver. Already there: qemu-user + binfmt,
gcc-arm-linux-gnueabihf, dtc, debugfs, jq, gh. sshpass 1.10 (installed
by the user 2026-11-30; SSH to both SD systems is by key, so it's only
for a board without the key, e.g. a fresh card or NEP's factory system). First run: all 19 kit PHP files pass php -l, nep-mqtt
compiles, shellcheck -S warning on zlg-chroot and the install scripts
gives only two SC2043 (deliberate one-item loops in zlg-chroot).
Before 2026-11-21 there was no PHP here (zlg-admin was linted on the
board).

## Vendor security report (2026-11-06)

The user plans to report NEP's vulnerabilities to the vendor. The report
and its findings are local only: ~/Working/NEP-BDG-256-security-report.md
(outside the public repository). Until NEP has been told and has had time
to respond, keep the findings out of everything committed (files and
commit messages); read the local report for the details. It covers
firmware 20230903 only (the user: reporting the old firmware would just
get "update"), with no serials, IDs or location, and states that it is
static analysis only. Never quote NEP's credentials anywhere.
The kit's gateways are not exposed to the findings that matter (details in
the local report).

Disclosure policy (the user, 2026-11-07): no finding is described in the
public repository until NEP has been notified and 90 days have passed
(or NEP has fixed them earlier and the user agrees). On 2026-11-07 both
branches' whole history was rewritten (filter-branch: README.md,
CLAUDE.md, zlg-web-port and four commit messages reworded) and
force-pushed; the kit's mitigations are described without saying why
(misetup not served, diagnostic/test pages routed to status, local-only).
The pre-rewrite history is in ~/Working/nep-modern-gateway-backup-20261107.git
(local only, never push it). To drop the old commits GitHub still served
by ID, the user had the repository deleted and recreated the same day
(same name, description, settings; both branches pushed, default
nep-fw-20210303); the old IDs now give 404. Never push from a clone made
before 2026-11-07 (it carries the old history). Writing new docs: say what
the kit does, not which weakness of NEP's it closes, and describe none of
the report's findings, not even indirectly.

## Repository and access

- GitHub: chill633/nep-modern-gateway (**public**; recreated 2026-11-07,
  see "Disclosure policy"; the old name chill633/claude no longer
  redirects). Keep identifying details out of
  everything committed (files and commit messages): gateway serial numbers
  and the real hostnames (NEP- + the serial's last five characters; the
  docs say NEP-xxxxx for the Old unit, NEP-yyyyy for the New one), inverter
  IDs, the user's location or coordinates, passwords, Wi-Fi details. On
  2026-11-06 they were removed from both branches' history (filter-branch,
  force-pushed). Use the IP addresses to reach the boards. Local
  checkout: ~/Working/nep-modern-gateway. gh is installed and logged in
  (delete_repo scope added 2026-11-07 for the recreate; the user may
  remove it).
- **nep-fw-20210303 is frozen (2026-11-11, the user's decision):** its
  README opens with a note that it is no longer updated (update the NEP
  firmware to 20230903, use this branch); this branch's README says the
  same at the top and in 7a. All work, shared parts included, now goes to
  nep-fw-20230903 directly: no more merges, worktrees or per-branch README
  wording. The local checkout is on nep-fw-20230903. The text below about
  merging and per-branch differences is history.
- Branches per NEP firmware major version (`major=` under [version] in
  /root/Gateway/gateway.cfg): **nep-fw-20210303** (the GitHub default
  until 2026-11-11, now nep-fw-20230903; the "Old"
  unit, minor 03, local web interface works; renamed from
  claude/m6g2c-trixie-kit) and **nep-fw-20230903** (the "New" unit; NEP
  hides its local web interface, which the kit brings back). The New unit
  runs nep-fw-20230903 since 2026-11-06: SD system debian@192.168.1.239,
  hostname NEP-yyyyy, web interface on port 80, local-only; details in that
  branch's CLAUDE.md. board-files/zlg/nep-firmware holds the branch's
  version; nep-firmware.sh's nep_fw_check runs in zlg-import (NAND's
  gateway.cfg) and install-web.sh (the copy's), --any-firmware skips it.
  Fixes to the shared parts (U-Boot, kernel, rootfs, watchdog, Wi-Fi, the
  zlg kit) are made on nep-fw-20210303 and merged into nep-fw-20230903.
- Working on nep-fw-20230903 without leaving this checkout: `git worktree
  add <scratch>/wt-20230903 nep-fw-20230903`, merge or edit there, push,
  then `git worktree remove`. To build its board bundle, copy the
  git-ignored board-files/zlg/web/deps/ and board-files/zlg/zlg-time.so
  into the worktree first.
- Parts of the README differ per branch on purpose: the firmware note and
  the Status note at the top, the summary's second paragraph (20230903 adds
  the restored local pages and cut cloud links), section 7's zlg-httpd row
  and hostname example (NEP-xxxxx / NEP-yyyyy), 7a's "installed and running
  on port 80 on ..." line and its list of when to compare on port 8080
  (each branch describes its own firmware first), section 9's 20230903
  test record, and section 9's line about the shared parts running on the
  other gateway (nep-fw-20210303 points to the 20230903 branch's README;
  nep-fw-20230903 points to the start of its own section 9), and section
  the Status note's and section 9's description of which gateway is in
  production. Section 7's "Email reports" bullet says "off on both
  gateways" on both branches. When merging nep-fw-20210303 into nep-fw-20230903,
  keep nep-fw-20230903's wording there (the top note conflicted once,
  2026-11-06), and check that board-files/zlg/nep-firmware still says
  20230903.
- Passwords aren't stored in the repository. The user gives them per
  session (SD systems: user debian; the New unit's factory system: root);
  keep them only in the session scratch folder and delete them when asked.
  The user plans to change them at the end of the project. On 2026-11-06
  all passwords and the scratch folders (copies of both units' software,
  including /etc/shadow and SSH host keys, the qemu test setup with NEP's
  pages and the Old unit's data, screenshots) were deleted at the user's
  request: ask for the passwords again before working on a board.
- Local files outside the repository, in ~/Working: m6g2c-trixie/ (the
  build tree; out/m6g2c-debian-trixie-armhf.img(.xz): 2026-11-05 for the
  New unit's card, 2026-11-08 for the reserve's, now the 2026-11-11 build), zlg-migrate.tar.gz (the last board bundle
  built from the checkout) and zlg-nep.tar.gz (NEP's web bundle from the
  Old unit; moved out of the repository folder, the only copy). The
  repository folder holds no vendor files; zlg-*.tar.gz is git-ignored
  anyway. Recreating a board bundle: `tar czf ../zlg-migrate.tar.gz -C
  board-files zlg` after fetch-deps.sh and building zlg-time.so.

## Working with the user

- Hardware access: over SSH with the passwords the user gives per session,
  or the user runs commands and pastes output. The serial console is
  output only (TX not connected). Never stop the production unit's
  services for tests that would interrupt its readings: since 2026-11-06
  that is the New unit (debian@192.168.1.239, NEP-yyyyy), not the Old one.
- Board: `debian@192.168.1.183` on Wi-Fi, hostname **NEP-xxxxx** (since
  2026-11-06; was m6g2c). zlg-chroot's set_hostname names the board
  `NEP-<last 5 characters of SN=>` from /srv/zlg/root/Gateway/sn (serial
  not recorded here) at each zlg-chroot start, updating /etc/hostname and the
  127.0.1.1 line in /etc/hosts; a fresh card is m6g2c (HOSTNAME_TARGET)
  until zlg-import. ZLG_HOSTNAME=0 in /etc/default/zlg keeps the name.
  Verified on the board. The router may know the board by its old name
  until the next DHCP renewal; use the IP address.
- `local.env` holds the Wi-Fi credentials; it is git-ignored. Keep it out of
  commits and shared files.
- Earlier tools: tools/decode-pinctrl.py, gpmi-raw-analyze.py, wpa-conf.py.
