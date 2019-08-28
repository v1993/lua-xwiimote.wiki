# Interface

Interface object represent WiiMote device connected to your system. It's Lua version of [`xwii_iface`](https://dvdhrm.github.io/xwiimote/api/group__device.html).

## `wii.iface(syspath)`
* C function: [`xwii_iface_new`](https://dvdhrm.github.io/xwiimote/api/group__device.html#gaa3e9517734189fe581dde3bb89e81d09)

Create new interface object. It don't have to be closed manually: object is finalized either by garbage collector or using `<toclose>` (in Lua 5.4+).

Arguments:

* `syspath` -- path to device you're trying to open. Use [`wii.monitor`](Monitor) to obtain one.

Return:

* New monitor object.

Error

* If object can't be created for some reason.

## `iface:get_fd()`
* C function: [`xwii_iface_get_fd`](https://dvdhrm.github.io/xwiimote/api/group__device.html#gae0bdc11457b4a6b84d16a4c82239b3a5)

Get file descriptor for polling. Never errors and result is always valid (until you pass bad object of course).

For polling mode usage take a look at [`simple_read.lua`](https://github.com/v1993/lua-xwiimote/blob/master/examples/simple_read.lua) example, where it's used together with [lgi](https://github.com/pavouk/lgi) library to trigger callback when WiiRemote button is pressed.

Return:

* File descriptor for polling (actual return value of C function). Can be used if you have some library which support polling from them (like lgi or LuaPosix). Read original docs for more information.

## `iface:watch([watch])`
* C function: [`xwii_iface_watch`](https://dvdhrm.github.io/xwiimote/api/group__device.html#ga27e8f9b73053d1603033d3a4fd067101)

Maps C function directly. Enable or disable [`watch`](Events#watch) events. Note: they are disabled by default.

Arguments:

* `watch` -- should `watch` events be enabled or disabled. Defaults to `false.`

Return:

* Standard `assert`-compatible notation.

## `iface:open(bitmask)`
* C function: [`xwii_iface_open`](https://dvdhrm.github.io/xwiimote/api/group__device.html#ga432d767dc77b12aa6f86f1d784174a28)

Open (start listening listening to) interfaces specified by bitmask. On error still try to open all requested interfaces.

Arguments:

* `bitmask` -- bitmask for requested interfaces (check out [constants](Constants) for (possibly ORed with `|`) values).

Return:

* Standard `assert`-compatible notation.

## `iface:close(bitmask)`
* C function: [`xwii_iface_close`](https://dvdhrm.github.io/xwiimote/api/group__device.html#gaca9a605d36b93af451102c03c468a9ab)

Close (stop listening listening to) interfaces specified by bitmask. This never fails (while this world is sane), so no value is returned.

* `bitmask` -- bitmask for interfaces to close (check out [constants](Constants) for (possibly ORed with `|`) values).

## `iface:opened()`
* C function: [`xwii_iface_opened`](https://dvdhrm.github.io/xwiimote/api/group__device.html#gaffb9507830c554ba34c30a053fd62baf)

Return currently opened intefaces in form of bitmask. Never fails and valid value is always returned.

Note: returned value may change between calls without any action from your side if extension was disconnected.

Return:

* bitmask for currently opened interfaces (AND with [constants](Constants) to check if one is).

## `iface:available()`
* C function: [`xwii_iface_available`](https://dvdhrm.github.io/xwiimote/api/group__device.html#gaa0ea234eb0b67ede2c5cb68576ddf0f7)

Return currently available intefaces in form of bitmask. Never fails and valid value is always returned.

Note: returned value may change between calls without any action from your side if extension was connected or disconnected.

Return:

* bitmask for currently available interfaces (AND with [constants](Constants) to check if one is).

## `iface:poll()`/`iface:dispatch()`
* C function: [`xwii_iface_dispatch`](https://dvdhrm.github.io/xwiimote/api/group__device.html#gaadebbb6a2f7f9b579552f04ec7e06ae9)

Read [event](Events) if one is ready. Both names correspond to the same function and there's absolutely no difference between them (unlike C ones where `poll` is deprecated for good reasons).

Return:

* [event](Events) if one was successfully read and parsed.
* `true` if event was received but failed to parse.
* `nil`  if no events are ready at the moment (`-EAGAIN` was returned).
* `nil` and string error message on error

You really want to check out next function as it is much more applicable for general usage.

## `iface:iter()`
* C function: [`xwii_iface_dispatch`](https://dvdhrm.github.io/xwiimote/api/group__device.html#gaadebbb6a2f7f9b579552f04ec7e06ae9)

Wrapper around [`iface:poll()`](Interface#ifacepollifacedispatch) for easier usage. It's basically the same as `iface.poll, iface`.  
It's useful with `for` loop. Check out [`simple_read.lua`](https://github.com/v1993/lua-xwiimote/blob/master/examples/simple_read.lua) for example usage.

## `iface:rumble([on])`
* C function: [`xwii_iface_rumble`](https://dvdhrm.github.io/xwiimote/api/group__device.html#ga695ed40bc40c90a6935472dc9b4db181)

Turn rumble on or off. *To make this command work, your application should open core interface in writable mode first.*

When your application exits, WiiRemote will automatically stop rumbling.

Arguments:

* `on` -- target state of rumbling. Defaults to `false`.

Return:

* Standard `assert`-compatible notation.

## `iface:get_led(led)`
* C function: [`xwii_iface_get_led`](https://dvdhrm.github.io/xwiimote/api/group__device.html#ga02ef7934408cd3938b2c4bc2d07d4d10)

Get status of LED.

Arguments:

* `led` -- number of LED to check (integer 1-4).

Return:

* State as boolean in standard `assert`-compatible notation. Note: as result may be `false`, don't actually wrap this into `assert` until you sure you want to!

## `iface:set_led(led)`
* C function: [`xwii_iface_set_led`](https://dvdhrm.github.io/xwiimote/api/group__device.html#gab9d9f2430ddd7f4940feb3cbc20267f3)

Turn led LED on or off. _You probably need root/sudo rights to use this_.

Arguments:

* `led` -- number of LED to turn on/off (integer 1-4).

Return:

* Standard `assert`-compatible notation.

## `iface:get_battery()`
* C function: [`xwii_iface_get_battery`](https://dvdhrm.github.io/xwiimote/api/group__device.html#gaea7e94790780b3bd9fd38d6f59d296d9)

Get battery state.

Return:

* Battery state (0%-100%) in standard `assert`-compatible notation.

## `iface:get_devtype()`
* C function: [`xwii_iface_get_devtype`](https://dvdhrm.github.io/xwiimote/api/group__device.html#ga73e1f2c199ec478278267f0e48b00321)

Get device type.

Return:

* Device type string in standard `assert`-compatible notation.

## `iface:get_extension()`
* C function: [`xwii_iface_get_extension`](https://dvdhrm.github.io/xwiimote/api/group__device.html#ga1aa63daf944bf58af75f68db5314d996)

Get extension type.

Note: returned value may change between calls without any action from your side if extension was connected or disconnected.

Return:

* Extension type string in standard `assert`-compatible notation.

## `iface:set_mp_normalization(x, y, z, factor)`
* C function: [`xwii_iface_set_mp_normalization`](https://dvdhrm.github.io/xwiimote/api/group__device.html#ga9042ea6656b4cfb016aab748859ff7c9)

Set MP normalization and calibration. Read original docs for details on why.

Arguments:

* `x`, `y`, `z` -- static values to add to or subtract from MotionPlus data.
* `factor` -- "used to perform runtime calibration. If it is 0 (the initial state), no runtime calibration is performed. Otherwise, the factor is used to re-calibrate the zero-point of MP data depending on MP input. This is an angoing calibration which modifies the internal state of the x, y and z values." -- that's what original docs say. No idea how to use, sorry.

Return:

* Standard `assert`-compatible notation.

## `iface:get_mp_normalization()`
* C function: [`xwii_iface_get_mp_normalization`](https://dvdhrm.github.io/xwiimote/api/group__device.html#ga9c38775ba36a6e7940d3ba381b444af5)

Get MP normalization and calibration. Read original docs for details on why. This call never fail.

Return:

* `x`, `y`, `z`, `factor` -- see above.

> Note that if the calibration factor is not 0, the normalization values may change depending on incoming MP data. Therefore, the data read via this function may differ from the values that you wrote to previously. However, apart from applied calibration, these value are the same as were set previously via xwii_iface_set_mp_normalization() and you can feed them back in later.