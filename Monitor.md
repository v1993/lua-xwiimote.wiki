# Monitor

Monitor object allow you to enumerate WiiRemotes connected to the system. It basically maps `xwii_monitor` functional adapted for Lua usage.

Examples:

* [`enumerate.lua`](https://github.com/v1993/lua-xwiimote/blob/master/examples/enumerate.lua) -- simple demo that prints all connected wiimotes twice and exits
* [`monitor.lua`](https://github.com/v1993/lua-xwiimote/blob/master/examples/monitor.lua) -- more complicated demo that first prints all connected wiimotes and then keeps printing newly connected ones

## `wii.monitor([poll, direct])`
* C function: [`xwii_monitor_new`](https://dvdhrm.github.io/xwiimote/api/group__monitor.html#ga39cc6669cc889f479fcaecb0785203ed)

Create new monitor object. Arguments are mapped 1-to-1 to C function with `false` assumed by default. Object don't have to be closed manually: it is finalized either by garbage collector or using `<toclose>` (in Lua 5.4+).

Arguments:

* `poll` -- should enumeration of newly connected devices be supported. Defaults to `false`.
* `direct` -- "kernel uevents should be used instead of udevd". No idea what it does, I just mapped it. Defaults to `false`.

Return:

* New monitor object or nothing on error.

## `monitor:set_blocking([blocking])`
* C function: [`xwii_monitor_get_fd`](https://dvdhrm.github.io/xwiimote/api/group__monitor.html#ga323b48e1899f359b7473f1b7a429f2b8)

Sets blocking mode for monitor. Return two values.

For polling mode usage take a look at [`monitor.lua`](https://github.com/v1993/lua-xwiimote/blob/master/examples/monitor.lua) example, where it's used together with [lgi](https://github.com/pavouk/lgi) library to trigger callback when WiiRemote is connected.

Arguments:

* `blocking` -- should blocking be enabled on this monitor. Defaults to `false`.

Return:

* Was operation successful. `false` only if was called on monitor with polling disabled;
* File descriptor for polling (actual return value of C function). Can be used if you have some library which support polling from them. Read original docs for more information. Always `-1` if first value is false.

Note: unlike interface descriptor, this one was noticed to fire false alarms. If you're using file descriptor for polling, **DO NOT** open it in blocking mode or you'll likely deadlock yourself.

## `monitor:poll()`
* C function: [`xwii_monitor_poll`](https://dvdhrm.github.io/xwiimote/api/group__monitor.html#gafec5cf05024b5a80ff35f2f69756c29a)

Maps C function directly. Basically, works this way:

* Returns path string for each connected WiiRemote.
* Returns `nil` __once__.
* If polling is enabled:
* * If blocking mode is enabled, locks until new WiiRemote is connected (if none were since last poll) and always return path.
* * If blocking mode is disabled, either return newly connected device or `nil` if none were.
* If polling is disabled, always return `nil`.

Refer to original docs for more details.

## `monitor:iter()`
* C function: [`xwii_monitor_poll`](https://dvdhrm.github.io/xwiimote/api/group__monitor.html#gafec5cf05024b5a80ff35f2f69756c29a)

Wrapper around `monitor:poll()` for easier usage. It's basically the same as `monitor.poll, monitor`.  
It's useful with `for` loop:

```Lua
local wii = require 'xwiimote'

local mon = wii.monitor()
print('Connected wiimotes:')
for path in mon:iter() do
	print(path)
end
```

This example will print all connected WiiRemotes and then exit.