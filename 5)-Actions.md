# Actions

<p align="justify">
Actions are events that cause the environment to evolve. Agents can attempt actions via their actuators. There are a number of <code>VWAction</code>s available to a cleaning agent, each is described below.</p>

## Physical Actions

- <p align="justify"><code>VWMoveAction</code>: it moves an agent from one adjacent location to another in the forward direction of the agent's current orientation. The action is impossible (and therefore will not be executed) if the <code>VWLocation</code> ahead is already occupied by another <code>VWActor</code> or does not exist (i.e., it is out-of-bounds).</p>
- <p align="justify"><code>VWTurnAction(direction: Direction)</code>: it turns an agent as specified by the parameter <code>direction</code>. Such <code>Direction</code> may be one of <code>Direction.right</code> and <code>Direction.left</code>.</p>
- <p align="justify"><code>VWCleanAction()</code>: it cleans a compatible dirt that currently resides at the agents location. A compatible dirt is one of correct <code>Colour</code> (orange for orange agents, green for green agents and both orange and green for white agents). The action is impossible (and, therefore, will ot be executed) if there is no dirt on the agent's <code>VWLocation</code> or if the dirt is not compatible.</p>
- <p align="justify"><code>VWIdleAction()</code>: it makes no changes to the environment state - it is the do-nothing action.</p>

## Code example with physical actions only

```python
def decide(self) -> Union[VWAction, Tuple[VWAction]]:
    # Assuming the method `__can_move_ahead()` is defined somewhere.
    if self.__can_move_ahead():
        return VWMoveAction()
    # Assuming the method `__left_free()` is defined somewhere.
    elif self.__left_free():
        return VWTurnAction(direction=Direction.left)
    # Assuming the method `__right_free()` is defined somewhere.
    elif self.__right_free():
        return VWTurnAction(direction=Direction.right)
    else:
        return VWIdleAction()
```

## Communicative Actions

- <p align="justify"><code>VWSpeakAction(message: Union[int, float, str, list, tuple, dict], recipients: Iterable, sender_id: str)</code>: it sends a <code>BccMessage</code> wrapping the content of <code>message</code> to another agent or group of agents. It requires a set of recipient IDs and some content. If <code>recipients</code> is an empty <code>List</code>, the message will be broadcasted to all <code>VWActor</code>s.</p>
- <p align="justify"><code>VWBroadcastAction(message: Union[int, float, str, list, tuple, dict], sender_id: str)</code>: equivalent to a <code>VWSpeakAction</code> with an empty <code>List</code> of recipients.</p>

<p align="justify">
An agent is able to send a single <code>BccMessage</code> (with 1 or more recipients) per cycle (via <code>VWSpeakAction</code> or <code>VWBroadcastAction</code>), and perform a single physical <code>VWAction</code> (any other action) per cycle. An example of the <code>decide()</code> method is given below.</p>

## Code example with communicative actions only

```python
def decide(self) -> Union[VWAction, Tuple[VWAction]]:
    # Assuming `self.__is_dirty()` is defined somewhere.
    if self.__is_dirty(coord=Coord(1,3)):
        # One's ID needs to be discovered via perception, and saved to an attribute such as `__my_id`.
        return VWSpeakAction(message="Location {} has {} dirt on it.".format(Coord(1,3), Colour.Orange), recipients=["Agent1", "Agent2"], sender_id=self.__my_id)
    else:
        # One's ID needs to be discovered via perception, and saved to an attribute such as `__my_id`.
        return VWBroadcastAction(message="Hello World!", sender_id=self.__my_id)
```

## Code example combining physical and communicative actions

```python
def decide(self) -> Union[VWAction, Tuple[VWAction]]:
    # Assuming the method `__should_clean()` is defined somewhere.
    if self.__should_clean():
        # One physical and one communicative action at most.
        # One's ID needs to be discovered via perception, and saved to an attribute such as `__my_id`.
        return VWCleanAction(), VWBroadcastAction(message="I am going to clean some dirt at {}.".format(Coord(2,4)), sender_id=self.__my_id)
    # Assuming the method `__should_move()` is defined somewhere.
    elif self.__should_move():
        return VWMoveAction()
    # Assuming the method `__should_turn_left()` is defined somewhere.
    elif self.__should_turn_left():
        return VWTurnAction(direction=Direction.left)
    else:
        return VWIdleAction()
```