# Version 4.2.2
## Status

<p align="justify">
Work in progress: being developed on the <a href="https://github.com/dicelab-rhul/vacuumworld/tree/dev">dev</a> branch, and incrementally merged into <a href="https://github.com/dicelab-rhul/vacuumworld/tree/master">master</a> through <a href="https://github.com/dicelab-rhul/vacuumworld/pulls">pull requests</a>.</p>

## Changes
* Explicit representation of the wall within a `VWLocation`.
* New `wall` API.
* New `effort` system that allows actors to keep track of their effort towards a goal. Every `VWAction` has a default effort value (overridable via the `efforts` parameter of `run()`). 
* Minor changes for better compatibility with `Python3.10`.


# Version 4.2.1
## Status
**OBSOLETE**.

## Changes
* Complete overhaul of the project design, structure, and code.
* Removed obsoleted content.
* Now the GUI runs in a separate Process.
* Implemented a cleaner exit, and management of `SIGINT` (CTRL+C) and `SIGTSTP` (CTRL+Z). 
* Fixed various crashes (e.g., a random crash with TK's `tag_lower`).
* Added the `tooltips` boolean parameter to `vacuumworld.run()` to toggle ON or OFF the button tooltips (ON by default).
* Extended the slider size to match the collective width of the buttons (+ spaces) below it.
* Implemented a GUI-less mode of operation, and the related `gui` boolean parameter for `vacuumworld.run()`.
* Replaced [pystarworlds](https://github.com/dicelab-rhul/pystarworlds) with [pystarworldsturbo](https://github.com/dicelab-rhul/pystarworldsturbo).
* Replaced the old and obsoleted tests with new ones (W.I.P.) and moved the `tests` directory outside `vacuumworld`.


# Version 4.1.8 
## Status
**OBSOLETE**.

## Changes
* Various bugfixes:
1. Fixed random crashes.
2. Fixed the size slider.
3. Fixed a bug with `time.sleep()` on macOS.
4. Fixed a bug with `__setattr__` on observers.
* Added tooltips to every button to explain what each of them is for.
* Added a guide button (on the main window) and a [?] button (on the simuation window) that will open the project's GitHub page in a new browser tab.
* Introduced a default_mind concept, as opposed to the white mind being the default one.
* Enhanced the save/load functionalities.
* Removed obsoleted content.
* New tests (not visible in the PyPI version).
* Improved the rescaling on different screen resolutions.
* Enhanced cross-OS compatibility.
* Added explicit management of SIGINT and SIGTSTP (when available).
* Improved the colour contrast on dark themes.
* Centered the main menu and simulation windows.