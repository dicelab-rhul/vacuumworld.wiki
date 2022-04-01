# Tips, Tricks and Additional Options

## Additional arguments of `run()`

In addition to the mind parameters described [[here|6) Installing and Running#Run]], the `run()` functions accepts the following optional parameters:

- `gui: bool` If `False`, runs VacuumWorld without the GUI, and starts the simulation automatically from a saved environment whose path must be provided via the `load` parameter. If `True`, or omitted, the regular GUI is used.

- `skip: bool` If `True` it will skip the initial screen and take you directly to the main simulation screen. This saves you having to click the Start button. If `False`, or omitted, the initial screen is visualised upon running VacuumWorld. It is ignored if `gui == False`.

- `play: bool` If `True`, it will automatically start the simulation upon pressing Start in the initial screen (i.e., it saves you having to press the Play button). It must be used in conjunction with `load`. If `False`, or omitted, the simulation will never start automatically. The simulation never starts automatically if a valid environment cannot be loaded from a file. It is ignored if `gui == False`.

- `load: str` The relative path of file (containing the saved environment) you wish to load. If omitted, or the file does not exist, or the file is invalid, nothing is loaded.

- `speed: int` Sets the simulation speed, `0` = slow, `0.999` = fast. If omitted, `0` is assumed (i.e., consecutive cycles will have a latency of 1 second between them). Any value < 0 or >=1 will return an error, and make VacuumWorld abruptly stop. **WARNING**: Python will approximate a value with too many `9`s to `1` (e.g., `0.999999999999999999999999999999999`). 

- `scale: int` Scales the graphics window by a factor (it should not be needed). If omitted, no scaling happens. It is ignored if `gui == False`.

- `tooltips: bool` Explicitly enables (`True`) or disables (`False`) the button tooltips. If omitted, the tooltips are enabled by default. It is ignored if `gui == False`.

- `efforts: Dict[str, int]` overrides the default effort value(s) for one or more of the actions.

### Example 1

The following code will automatically start the simulation from a saved configuration with the specified mind.

`run(default_mind=MyMind(), skip=True, load='mygrid.json', play=True)`

### Example 2

The following code will scale (magnify) the graphics by a factor of 2, and disable the tooltips.

`run(default_mind=MyMind(), scale=2, tooltips=False)`

### Example 3

The following code will decrease the latency between cycles from 1 second to 0.1 seconds.

`run(default_mind=MyMind(), speed=0.9)`

### Example 4

The following code will override the default effort value (`1`) for `VWMoveAction` and `VWTurnAction`. Please note that the action names are specified as class names (not strings), and the effort values must be integers.

`run(default_mind=MyMind(), efforts={VWMoveAction: 10, VWTurnAction: 5})`


## Using subclasses to better organise the agent minds

Section [[6|6)-Installing-and-Running]] illustrates the relationship between `default_mind`, and the coloured minds in `run()`. From a conceptual point of view, it is possible that the coloured minds share some common behaviours, while differing on more specific ones. It is possible to capture such idea with a configuration consisting of a super class containing the common behaviours, and subclasses specyfing the peculiar ones.

The following is a simple example of smart subclassing which shows two mind surrogates, one of which is a subclass of the other. The subclass (`OrangeMind`) inherits the `DefaultMind`'s  methods (including `revise()`). It also overrides the `decide()` method by turning left rather than right.

```python
# ...

class DefaultMind(ActorMindSurrogate):
    def decide(self) -> Union[VWAction, Tuple[VWAction]]:
        return VWTurnAction(direction=Direction.right)

    def revise(self, observation: Observation, messages: Iterable[BccMessage]) -> None:
        pass

class OrangeMind(DefaultMind):
    def decide(self) -> Union[VWAction, Tuple[VWAction]]:
        return VWTurnAction(direction=Direction.left)

# default_mind cannot be left unassigned, because not all the coloured minds are assigned.
run(default_mind=DefaultMind(), orange_mind=OrangeMind())
```