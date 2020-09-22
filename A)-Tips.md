# Tips, Tricks and Additional Options

## Running with `vacuumworld.run`

There are a number of additional arguments that can be passed when
running Vacuum World to make your life easier.

-   `skip`: `True` will skip the initial screen and take you directly to the main simulation screen. This saves you having to click `start`! default: `False`.

-   `play`: `True` will automatically start the simulation on run. Must be used in conjunction with `load`. default: `False`.

-   `load`: The name of file you wish to load. default: `None`.

-   `speed`: `[0-1]` sets the simulation speed, `0` = slow, `1` = fast. **default:** 0.

-   `scale` : Scales the graphics window by a factor, this is useful if you have a 4k screen (currently a work around).

**Example:** `vacuumworld.run(MyMind(), skip=True, load='mygrid.vw',
play=True)` will automatically start a saved configuration
with the specified mind.

**IMPORTANT:** all additional parameters will be ignored during marking.
