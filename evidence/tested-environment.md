# Tested environment

- Console: retail PlayStation 4, system software 14.05.
- Browser: stock PS4 browser/WebKit, no HEN/GoldHEN, no devkit.
- Host: private LAN research host serving the PoC over HTTP on port 8080.
- Final loader: MERIDIAN v157 (static during run; one button; automatic session freshness).
- Package source: env157 / routeoob oob106 (env155 code plus the v157 loader page).
- Root evidence:
  - 2026-12-22 20:23:35-20:23:41, `mxyz315m-q65gno7ws4` (v157 loader): `uid=0 euid=0 pid=66`, `sb585=0`.
  - 2026-12-22 19:38:53-19:39:00, `mxyxhlz3-h9vijswlb7` (env153): `uid=0 euid=0 pid=68`.
  - 2026-12-22 19:47:36-19:47:49, `mxyxsxd1-mi6416a2vbo` (env154): `uid=0 euid=0 pid=73`, live `sb585=0`.
- Network addresses in this package are TEST-NET-1 placeholders: host `192.0.2.28`, console `192.0.2.20`. The original addresses are intentionally not included.

The v157 run proves the final loader end-to-end; the sample is small and the exploit remains stochastic.
