# Version 4.4.2
## Status

<p align="justify">Available on the <a href="https://github.com/dicelab-rhul/vacuumworld/tree/main">main</a> branch. New features for future versions (as well as bugfixes) are being developed on the <a href="https://github.com/dicelab-rhul/vacuumworld/tree/dev">dev</a> branch.</p>

## Changes
* <p align="justify">Replaced an obsolete dependency.</p>

# Version 4.4.0 ~ 4.4.1
## Status

**OBSOLETE** and **UNAVAILABLE**

## Changes
* <p align="justify">Enhanced the LLM integration with additional logging capabilities and a mandatory fallback in case of API error.</p>
* <p align="justify">Modernised the installation via pip.</p>
* <p align="justify">Improved the auto-updater.</p>

# Version 4.3.9
## Status

**OBSOLETE** and **UNAVAILABLE**

## Changes

* <p align="justify">Updated <code>pystarworldsturbo</code> version to <code>1.2.9</code>.</p>
* <p align="justify">Updated <code>pyjoptional</code> version to <code>1.1.3</code>.</p>
* <p align="justify">Implemented LLM integrations.</p>

# Version 4.3.8
## Status

**OBSOLETE** and **UNAVAILABLE**

## Changes

* <p align="justify">Updated PyStarWorldsTurbo to version 1.2.8.</p>
* <p align="justify">Replaced <code>dict[str, Any]</code> with <code>dict[str, JSONValue]</code> when appropriate.</p>

# Version 4.3.7
## Status

**OBSOLETE** and **UNAVAILABLE**

## Changes

* <p align="justify">Added a PyDoc.</p>

# Version 4.3.5 ~ 4.3.6
## Status

**OBSOLETE** and **UNAVAILABLE**

## Changes

**N/A**

# Version 4.3.4
## Status

**OBSOLETE** and **UNAVAILABLE**

## Changes
* <p align="justify">Improved error messages.</p>

# Version 4.3.3
## Status

**OBSOLETE** and **UNAVAILABLE**

## Changes
* <p align="justify">Improved type hints.</p>
* <p align="justify">Updated <code>pystarworldsturbo</code> version to <code>1.2.3</code>.</p>
* <p align="justify">Updated <code>pyjoptional</code> version to <code>1.1.1</code>.</p>
* <p align="justify">Removed support for Python 3.9.</p>
* <p align="justify">Added <code>pymonitors</code> as a backup to look for available displays.</p>

# Version 4.3.0 ~ 4.3.2
## Status

**OBSOLETE** and **UNAVAILABLE**

## Changes

**N/A**

# Version 4.2.9
## Status

**OBSOLETE** and **UNAVAILABLE**

## Changes
* <p align="justify">Replaced <code>Optional</code> with <code>PyOptional</code>.</p>
* <p align="justify">Improved the type hints.</p>
* <p align="justify">Updated <code>pystarworldsturbo</code> version to <code>1.1.6</code>.</p>
* <p align="justify">Removed the unofficial support for Python 3.8.</p>

# Version 4.2.8
## Status

**OBSOLETE** and **UNAVAILABLE**

## Changes
* <p align="justify">Refactored, renamed, and reorganised most classes and files. <b>WARNING</b>: this breakes compatibility with all previous versions.</p>
* <p align="justify">Re-implemented <code>Coord</code> (now <code>VWCoord</code> - see above) as a standalone class, rather than a subclass of <code>NamedTuple</code>.</p>
* <p align="justify">Streamlined the process of loading a <code>VWEnvironment</code> from a saved state.</p>
* <p align="justify">Expanded the <code>VWObservation</code> API with a new method that returns the ID of the <code>VWActor</code> that is the presumed observer.</p>
* <p align="justify">Added some API methods to <code>VWActorAppearance</code> to check whether the <code>VWActor</code> the <code>VWActorAppearance</code> refers to is facing a certain <code>VWOrientation</code>.</p>
* <p align="justify">Fixed a bug where previously a new <code>VWActor</code> dropped into the <code>VWEnvironment</code> while the simulation is stopped would have no <code>VWObservation</code> on its first cycle.</p>
* <p align="justify">Adapted the tests to the new <code>VWCoord</code> class.</p>
* <p align="justify">Added docstrings.</p>
* <p align="justify">Enhanced the debug.</p>
* <p align="justify">Updated <code>pystarworldsturbo</code> version to <code>1.1.2</code>.</p>
<br/>

# Version 4.2.7
## Status

<p align="justify">
Available on the <a href="https://github.com/dicelab-rhul/vacuumworld/tree/4_2_7">4_2_7</a> branch.</p>

## Changes
* <p align="justify">Replaced <code>VWGUI</code> and <code>VWGuilessRunner</code> with <code>VWGUIRunner</code> and <code>VWGUIlessRunner</code>, both inheriting from <code>VWRunner</code>.</p>
* <p align="justify">Created the package <code>vacuumworld.runner</code> for <code>VWRunner</code> and its children.</p>
* <p align="justify">Enhanced <code>Coord</code> to support basic operations between <code>Coord</code> objects.</p>
* <p align="justify">Added the <code>examples</code> folder with a code example.</p>
* <p align="justify">Transformed <code>ConfigManager</code> in a class with only static methods.</p>
* <p align="justify">Enhanced version checking for VacuumWorld and Python.</p>
* <p align="justify">Refactored <code>AutocompleteEntry</code>.</p>
* <p align="justify">Added a fallback to GUI-less mode if no monitors are available.</p>
* <p align="justify">Added <code>bytes</code> to the supported content types of messages.</p>
* <p align="justify">Adapted the tests to the new classes.</p>
* <p align="justify">Updated <code>pystarworldsturbo</code> version to <code>1.1.1</code>.</p>
<br/>

# Version 4.2.6
## Status

<p align="justify">
Available on the <a href="https://github.com/dicelab-rhul/vacuumworld/tree/4_2_6">4_2_6</a> branch.</p>

## Changes
* <p align="justify">Reorganised the <code>vacuumworld</code> module by creating the <code>VacuumWorld</code> class. This particular change is back-compatible with version <code>4.2.5</code>.</p>
* <p align="justify">Changed the anti-spoofing mechanism for <code>VWSpeakAction</code> and <code>VWBroadcastAction</code>. Now whether or not spoofing the sender ID results in a <code>failure</code> (i.e., the message will not being delivered), depends on the <code>sender_id_spoofing_allowed</code> boolean setting that can be customised in <code>config.json</code>.</p>
* <p align="justify">Updated <code>pystarworldsturbo</code> version to <code>1.1.0</code>.</p>
<br/>

# Version 4.2.5
## Status

<p align="justify">
Available on the <a href="https://github.com/dicelab-rhul/vacuumworld/tree/4_2_5">4_2_5</a> branch.</p>

## Changes
* <p align="justify">Added an anti-spoofing mechanism to <code>VWSpeakAction</code> and <code>VWSpeakAction</code>. Now spoofing the sender ID will result in a <code>failure</code>, and the message will not be delivered.</p>
* <p align="justify">Updated <code>pystarworldsturbo</code> version to <code>1.0.9</code>.</p>
<br/>

# Version 4.2.4
## Status

**OBSOLETE** and **UNAVAILABLE**

## Changes
* <p align="justify">Fixed a minor bug with the <code>saveload</code> module.</p>
* <p align="justify">General code cleanup.</p>
* <p align="justify">Updated <code>pystarworldsturbo</code> version to <code>1.0.7</code>.</p>
* <p align="justify">New and improved tests.</p>
* <p align="justify">Added version check.</p>
<br/>

# Version 4.2.3
## Status

**OBSOLETE** and **UNAVAILABLE**

## Changes
* <p align="justify">Better management of custom exceptions.</p>
* <p align="justify">Bugfix: the <code>Observation</code> perceived by a <code>VWActor</code> does not lag behind anymore when a <code>VWPhysicalAction</code> and a <code>VWCommunicativeAction</code> are attempted together in the same cycle.</p>
* <p align="justify">The wall is now hightlighted in GUI-less mode.</p>
<br/>

# Version 4.2.2
## Status

**OBSOLETE** and **UNAVAILABLE**

## Changes
* <p align="justify">Explicit representation of the wall within a <code>VWLocation</code>.</p>
* <p align="justify">New <code>wall</code> API.</p>
* <p align="justify">New <code>effort</code> system that allows actors to keep track of their effort towards a goal. Every <code>VWAction</code> has a default effort value (overridable via the <code>efforts</code> parameter of <code>run()</code>).</p>
* <p align="justify">Minor changes for better compatibility with <code>Python3.10</code>.</p>
* <p align="justify">Renamed the <code>master</code> branch to <code>main</code>.</p>
<br/>

# Every other previous version
## Status

**OBSOLETE** and **UNAVAILABLE**

## Changes

**N/A**