# Version 4.2.5
## Status

<p align="justify">
Work in progress: being developed on the <a href="https://github.com/dicelab-rhul/vacuumworld/tree/dev">dev</a> branch, and incrementally merged into <a href="https://github.com/dicelab-rhul/vacuumworld/tree/main">main</a> through <a href="https://github.com/dicelab-rhul/vacuumworld/pulls">pull requests</a>.</p>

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