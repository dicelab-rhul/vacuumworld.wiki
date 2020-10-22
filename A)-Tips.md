# Tips, Tricks and Additional Options

## Running with `vacuumworld.run`

There are a number of additional arguments that can be passed when
running Vacuum World to make your life easier.

-   `skip`: `True` will skip the initial screen and take you directly to the main simulation screen. This saves you having to click `start`! **default**: `False`.

-   `play`: `True` will automatically start the simulation on run. Must be used in conjunction with `load`. **default**: `False`.

-   `load`: The name of file you wish to load. **default**: `None`.

-   `speed`: `[0-1]` sets the simulation speed, `0` = slow, `1` = fast. **default**: 0.

-   `scale` : Scales the graphics window by a factor (it should not be needed).

-   `tooltips` : _(Version 4.1.9+)_ `[True|False]` explicitly enables of disables the button tooltips (**enabled by default**).

**Example:** `vacuumworld.run(MyMind(), skip=True, load='mygrid.vw',
play=True)` will automatically start a saved configuration
with the specified mind.

**IMPORTANT:** all additional parameters will be ignored during marking.

## Using subclasses to better organise the agent minds

Section [[6|6)-Installing-and-Running]] illustrates the relationship between `default_mind`, and the coloured minds in `vacuumworld.run()`. From a conceptual point of view, it is possible that the coloured minds share some common behaviours, while differing on more specific ones. It is possible to capture such idea with a configuration consisting of a super class containing the common behaviours, and subclasses specyfing the peculiar ones.

The following is an example of smart subclassing. Note that, for convenience, the default mind has been used as a super class. The `DefaultMind`'s `revise()` method is inherited by `OrangeMind`.

```python
import random
import vacuumworld
from vacuumworld.vwc import action, direction

class DefaultMind():
    def decide(self):
        return action.turn(direction.right)

    def revise(self, observation, messages):
        self.observation = observation
        self.messages = messages

class OrangeMind(DefaultMind):
    def decide(self):
        return action.turn(direction.left)

# default_mind cannot be left unassigned, because not all the coloured minds are assigned.
vacuumworld.run(default_mind=DefaultMind(), orange_mind=OrangeMind())
```