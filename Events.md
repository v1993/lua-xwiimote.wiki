# Events

`lua-xwiimote` use tables to represent various event types. You need to check available keys to get event type.

Following entries provide brief description of event type and values that are stored in table.

## Any event

Every single event provide timestamp in two versions:

| Key | Meaning |
| --- | ------- |
|`timestamp`| When event was fired. It's fractional number in seconds useful for approximation but not for accurate calculations. |
| `timestamp_full` | When event was fired. It is table with two integer fields `sec` for seconds and `usec` for _nanoseconds_ (not microseconds!) directly mapping [source `struct timeval`](https://dvdhrm.github.io/xwiimote/api/structxwii__event.html#a54602532ade4658bcaa720fdcfef2a9b). Use it when you need accurate data. |

## Button
* C constant: [`XWII_EVENT_KEY`](https://dvdhrm.github.io/xwiimote/api/group__events.html#gga8ba95032bfb6f10eded001b9b7cacad2a24eb74434954fd76e60ff1582f6ec2bf)

This event is fired when one of buttons on WiiMote change its state.

| Key | Meaning |
| --- | ------- |
|`key`| String representing affected button |
| `state` | `0` = button up, `1` = button down, `2` = auto repeat (never got this one) |

## Accelerometer
* C constant: [`XWII_EVENT_ACCEL`](https://dvdhrm.github.io/xwiimote/api/group__events.html#gga8ba95032bfb6f10eded001b9b7cacad2a62097e70c20cf33c5707c1f1678be023)

Data from WiiMote built-in accelerometer, describing its (surprise!) acceleration.

My tests show range (-410; 410];

| Key | Meaning |
| --- | ------- |
|`accel`| Table with integers `x`/`y`/`z` with corresponding meanings |

## IR camera
* C constant: [`XWII_EVENT_IR`](https://dvdhrm.github.io/xwiimote/api/group__events.html#gga8ba95032bfb6f10eded001b9b7cacad2af61f2aeab60663c329e64794621a7ac0)

Data from WiiRemote IR camera. _Please note that in order to workaround https://github.com/dvdhrm/xwiimote/issues/88 zero values are ignored._

In my experience, ranges are the following:

* x -- (0; 1016]
* y -- (0; 760]

| Key | Meaning |
| --- | ------- |
|`ir`| Array of tables with found light sources, each with fields `x` and `y` |

## Balance board
* C constant: [`XWII_EVENT_BALANCE_BOARD`](https://dvdhrm.github.io/xwiimote/api/group__events.html#gga8ba95032bfb6f10eded001b9b7cacad2ad2944ff7cf59b49bffaad4f8af86f87a)

Weight data from balance board.

| Key | Meaning |
| --- | ------- |
|`balance`| Array of integers of weight-values |

## Motion plus
* C constant: [`XWII_EVENT_MOTION_PLUS`](https://dvdhrm.github.io/xwiimote/api/group__events.html#gga8ba95032bfb6f10eded001b9b7cacad2a6d940931e0fdf09ff1fa56baac491a0c)

Motion-Plus gyroscope data, describing rotational speed of the first.

Range is to be questioned, but I think ±335160 is a good guess.

| Key | Meaning |
| --- | ------- |
|`mplus`| Table with integers `x`/`y`/`z` with corresponding meanings |

## Pro Controller button
* C constant: [`XWII_EVENT_PRO_CONTROLLER_KEY`](https://dvdhrm.github.io/xwiimote/api/group__events.html#gga8ba95032bfb6f10eded001b9b7cacad2a2535ac9b4ea10f00f1cad4ed15d1aef0)

This event is fired when one of buttons on Pro Controller change its state.

| Key | Meaning |
| --- | ------- |
|`pro_key`| String representing affected button |
| `state` | `0` = button up, `1` = button down, `2` = auto repeat |

## Pro Controller joystick
* C constant: [`XWII_EVENT_PRO_CONTROLLER_MOVE`](https://dvdhrm.github.io/xwiimote/api/group__events.html#gga8ba95032bfb6f10eded001b9b7cacad2adfd7602d027d4d2d504ff3d5332db2f1)

This event carry data of Pro Controller joysticks.

| Key | Meaning |
| --- | ------- |
|`pro_move`| Table with two elements: `left` and `right`, each containing fields `x` and `y` with absolute positions of each joystick |

## Watch
* C constant: [`XWII_EVENT_WATCH`](https://dvdhrm.github.io/xwiimote/api/group__events.html#gga8ba95032bfb6f10eded001b9b7cacad2ae917df212015ee61e0b895d3c2e2f397)

> This event is sent whenever an extension was hotplugged (plugged or unplugged), a device-detection finished or some other static data changed which cannot be monitored separately.

> An application should check what changed by examining the device is testing whether all required interfaces are still available. Non-hotplug aware devices may discard this event.

> This event is also returned if an interface is closed because the kernel closed our file-descriptor (for whatever reason). This is returned regardless whether you watch for hotplug events or not.

Please note that this event is disabled by default and can be enabled by using [`iface:watch(true)`](Interface#ifacewatchwatch) except for case when device got unplugged (as said in quote above).

| Key | Meaning |
| --- | ------- |
|`watch`| Always `true` as this event have no payload |