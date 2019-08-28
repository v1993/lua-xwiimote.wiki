# Constants

lua-xwiimote export constants for all available interfaces. They are supposed to be used in form of bitmask to form different combination.

All of constants are exported into main module's table. Following table lists all of them:

| Lua constant | C constant | Description |
| ------------ | ---------- | ----------- |
| `core`       | [`XWII_IFACE_CORE`](https://dvdhrm.github.io/xwiimote/api/group__device.html#gga781852d892d1184331701a9147497d91a1d50c36edc089416557d814398f66a02) | Core interface for buttons and rumbling (in write mode) |
| `accel`      | [`XWII_IFACE_ACCEL`](https://dvdhrm.github.io/xwiimote/api/group__device.html#gga781852d892d1184331701a9147497d91aeaecff3a5dcd70b941a36483c6fdf6c9) | Accelerometer interface |
| `ir`         | [`XWII_IFACE_IR`](https://dvdhrm.github.io/xwiimote/api/group__device.html#gga781852d892d1184331701a9147497d91ad86c46c0dee8fc8755e7304a8ee5bbbb) | IR camera interface |
| `mplus`      | [`XWII_IFACE_MOTION_PLUS`](https://dvdhrm.github.io/xwiimote/api/group__device.html#gga781852d892d1184331701a9147497d91a8d9bed7f2ccad79149f6d2aff1b37081) | MotionPlus interface |
| `nunchuk`    | [`XWII_IFACE_NUNCHUK`](https://dvdhrm.github.io/xwiimote/api/group__device.html#gga781852d892d1184331701a9147497d91aa2f1390c3ed47b404b3c241632435916) | Nunchuk interface (seem to do nothing) |
| `classic`    | [`XWII_IFACE_CLASSIC_CONTROLLER`](https://dvdhrm.github.io/xwiimote/api/group__device.html#gga781852d892d1184331701a9147497d91a5ebe169cd83e389c9178e3030244c439) | Classic Controller interface (seem to do nothing) |
| `balance`    | [`XWII_IFACE_BALANCE_BOARD`](https://dvdhrm.github.io/xwiimote/api/group__device.html#gga781852d892d1184331701a9147497d91a55080e2c6b453a1055692d01f4e57866) | Balance board interface |
| `pro`        | [`XWII_IFACE_PRO_CONTROLLER`](https://dvdhrm.github.io/xwiimote/api/group__device.html#gga781852d892d1184331701a9147497d91a2fbaf95f53fb6c37418104434c690fec) | Pro Controller interface |
| `all`        | [`XWII_IFACE_ALL`](https://dvdhrm.github.io/xwiimote/api/group__device.html#gga781852d892d1184331701a9147497d91a563ca6a91f8288fab92418bbcf0ef99e) | Special flag that ORs all other interfaces |
| `writable`   | [`XWII_IFACE_WRITABLE`](https://dvdhrm.github.io/xwiimote/api/group__device.html#gga781852d892d1184331701a9147497d91ab6447f677b72d4842de2476921b31b1e) | Flag to open interfaces in writable mode (use with core to enable rumbling) |