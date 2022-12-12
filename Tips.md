# Tips, Tricks and Additional Options

## Additional arguments of `run()`

<p align="justify">
In addition to the mandatory arguments described [[here|Installing and Running#How to run VacuumWorld]], the <code>run()</code> function accepts the following optional arguments:<p>

- <p align="justify"><code>gui: bool</code> If <code>False</code>, runs VacuumWorld without the GUI, and starts the simulation automatically from a saved environment whose path must be provided via the <code>load</code> parameter. If <code>True</code>, or omitted, the regular GUI is used.</p>

- <p align="justify"><code>skip: bool</code> If <code>True</code> it will skip the initial screen and take you directly to the main simulation screen. This saves you having to click the Start button. If <code>False</code>, or omitted, the initial screen is visualised upon running VacuumWorld. It is ignored if <code>gui == False</code>.</p>

- <p align="justify"><code>play: bool</code> If <code>True</code>, it will automatically start the simulation upon pressing Start in the initial screen (i.e., it saves you having to press the Play button). It must be used in conjunction with <code>load</code>. If <code>False</code>, or omitted, the simulation will never start automatically. The simulation never starts automatically if a valid environment cannot be loaded from a file. It is ignored if <code>gui == False</code>.</p>

- <p align="justify"><code>load: str</code> The relative path of file (containing the saved environment) you wish to load. If omitted, or the file does not exist, or the file is invalid, nothing is loaded.</p>

- <p align="justify"><code>speed: float</code> Sets the simulation speed, <code>0</code> = slow, <code>0.999</code> = fast. If omitted, <code>0</code> is assumed (i.e., consecutive cycles will have a latency of 1 second between them). Any value <code>&lt; 0</code> or <code>&ge; 1</code> will return an error, and make VacuumWorld abruptly stop. <b>WARNING</b>: Python will approximate a value with too many <code>9</code>s to <code>1</code> (e.g., <code>0.99999999999999999999</code>).</p>

- <p align="justify"><code>scale: float</code> Scales the graphics window by a factor (it should not be needed). If omitted, no scaling happens. It is ignored if <code>gui == False</code>. The allowed values range from <code>0</code> to <code>2.5</code> (both inclusive). A <code>0</code> value is equivalent to omitting the argument completely.</p>

- <p align="justify"><code>tooltips: bool</code> Explicitly enables (<code>True</code>) or disables (<code>False</code>) the button tooltips. If omitted, the tooltips are enabled by default. It is ignored if <code>gui == False</code>.</p>

- <p align="justify"><code>efforts: Dict[str, int]</code> Overrides the default <code>VWActionEffort</code> value(s) for one or more of the actions.</p>

- <p align="justify"><code>total_cycles: int</code> Makes any simulations stop and closes VacuumWorld after <code>total_cycles</code> cycles. The allowed values are non-negative integers. A <code>0</code> value is equivalent to omitting the argument completely. Omitting the argument makes every simulation continue indefinitely.</p>

### Example 1

<p align="justify">
The following code will automatically start the simulation from a saved configuration with the specified mind.</p>

`run(default_mind=MyMind(), skip=True, load='mygrid.json', play=True)`

### Example 2

<p align="justify">
The following code will scale (magnify) the graphics by a factor of 2, and disable the tooltips.</p>

`run(default_mind=MyMind(), scale=2, tooltips=False)`

### Example 3

<p align="justify">
The following code will decrease the latency between cycles from 1 second to 0.1 seconds. Any simulation will also stop after 10 cycles.</p>

`run(default_mind=MyMind(), speed=0.9, total_cycles=10)`

### Example 4

<p align="justify">
The following code will override the default effort value (<code>1</code>) for <code>VWMoveAction</code> and <code>VWTurnAction</code>. Please note that the action names are specified as class names (not strings), and the effort values must be integers.</p>

`run(default_mind=MyMind(), efforts={"VWMoveAction": 10, "VWTurnAction": 5})`


## Using subclasses to better organise the agent minds

<p align="justify">
The relationship between <code>default_mind</code>, and the coloured minds in <code>run()</code> is explained in detail <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/Installing-and-Running#notes-regarding-how-to-run-vacuumworld">here</a>. From a conceptual point of view, it is possible that the coloured minds share some common behaviours, while differing on more specific ones. It is possible to capture such idea with a configuration consisting of a super class containing the common behaviours, and subclasses specyfing the peculiar ones.</p>

<p align="justify">
The following is a simple example of smart subclassing which shows two mind surrogates, one of which is a subclass of the other. The subclass (<code>OrangeMind</code>) inherits the <code>DefaultMind</code>'s  methods (including <code>revise()</code>). It also overrides the <code>decide()</code> method by turning left rather than right.</p>

```python
#!/usr/bin/env python3

# ... imports here ...


class DefaultMind(ActorMindSurrogate):
    def __init__(self) -> None:
        super(DefaultMind, self).__init__()

    def revise(self, observation: VWObservation, messages: Iterable[BccMessage]) -> None:
        self.__observation: VWObservation = observation

    def decide(self) -> Union[VWAction, Tuple[VWAction]]:
        return VWTurnAction(VWDirection.left)

    # Explicit getter for `self.__observation`.
    def get_observation(self) -> VWObservation:
        return self.__observation


class OrangeMind(DefaultMind):
    def __init__(self) -> None:
        super(OrangeMind, self).__init__()

    def revise(self, observation: VWObservation, messages: Iterable[BccMessage]) -> None:
        # Calling the parent `revise(...)`
        DefaultMind.revise(self, observation, messages)

        # Calling the getter defined in the parent class.
        print(self.get_observation())

    def decide(self) -> Union[VWAction, Tuple[VWAction]]:
        return VWTurnAction(VWDirection.right)


if __name__ == "__main__":
    # default_mind cannot be left unassigned, because not all the coloured minds are assigned.
    run(default_mind=DefaultMind(), orange_mind=OrangeMind())

```

<p align="justify">Please remember to define getter methods for sub-classes to be able to access private attributes of ancestor classes (e.g., <code>get_observation()</code> in the example above).</p>

## Printing a `VWObservation`

<p align="justify">VacuumWorld provides two different ways to print an <code>VWObservation</code> object. The first option is to simply use <code>print(observation)</code> which, assuming an <code>VWObservation</code> named <code>observation</code>, will print a compact version of it. The second option is to use <code>print(observation.pretty_format())</code> which, assuming an <code>VWObservation</code> named <code>observation</code>, will print a well-formatted JSON version of it.</p>