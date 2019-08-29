# Examples

This page provides a brief description of each example included with this library.

## Basic (no extra dependencies)

* [`enumerate.lua`](https://github.com/v1993/lua-xwiimote/blob/master/examples/enumerate.lua) -- simple demo that prints all connected WiiMotes twice and exits.

* [`info.lua`](https://github.com/v1993/lua-xwiimote/blob/master/examples/info.lua) -- a little bigger example that reads static information about every WiiMote and prints it.

## Basic (depend on [lgi](https://github.com/pavouk/lgi) for polling functionality)

* [`monitor.lua`](https://github.com/v1993/lua-xwiimote/blob/master/examples/monitor.lua) -- more complicated demo that first prints all connected WiiMotes and then keeps printing newly connected ones.

* [`simple_read.lua`](https://github.com/v1993/lua-xwiimote/blob/master/examples/simple_read.lua) -- this demo opens first found WiiRemote (**and so do following ones**) and then prints button presses on it and ProController (if one is connected).

* [`set_led.lua`](https://github.com/v1993/lua-xwiimote/blob/master/examples/set_led.lua) -- take input as one 4-char long string of 0's and 1's and set WiiRemote LEDs accordingly. _Please note that this one may require root/sudo rights._

* [`test_rumble.lua`](https://github.com/v1993/lua-xwiimote/blob/master/examples/test_rumble.lua) -- use ENTER to turn rumble on/off.

## GUI examples (depend on [lgi](https://github.com/pavouk/lgi) for polling functionality and GTK+)

* [`buttons_demo.lua`/`buttons_demo.glade`](https://github.com/v1993/lua-xwiimote/blob/master/examples/buttons_demo.lua) -- show fancy GTK+ window which display buttons currently pressed on your WiiRemote.

* [`ir_demo.lua`/`area_demo.glade`](https://github.com/v1993/lua-xwiimote/blob/master/examples/ir_demo.lua) -- draw IR sources reported by WiiRemote on the screen with dots (using `GtkDrawingArea`).

* [`movement_demo.lua`/`area_demo.glade`](https://github.com/v1993/lua-xwiimote/blob/master/examples/movement_demo.lua) -- show data reported by accelerometer or MotionPlus as lines like `wiishow` does (using `GtkDrawingArea`). *To use MotionPlus, pass any argument.*