# Version 4.1.9 (work in progress)

* Fixed a random crash with TK's `tag_lower`.
* Added the `tooltips` boolean parameter to `vacuumworld.run()` to toggle ON or OFF the button tooltips (ON by default).
* Extended the slider size to match the collective width of the buttons (+ spaces) below it.


# Version 4.1.8 (stable - now on PyPI)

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