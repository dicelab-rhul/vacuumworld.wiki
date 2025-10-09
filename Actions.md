# Actions

<p align="justify">
A <code>VWAction</code> is an <code>Event</code> that may cause the <code>VWEnvironment</code> to evolve. A <code>VWAction</code> can be attempted by a particular <code>VWActor</code> via a specific subclass of <code>VWActuator</code>. In particular, a <code>VWPhysicalAction</code> is attempted via a <code>VWPhysicalActuator</code>, while a <code>VWCommunicativeAction</code> is attempted via a <code>VWCommunicativeActuator</code>. <code>VWAction</code> is an ancestor class to both <code>VWPhysicalAction</code>, and <code>VWCommunicativeAction</code>. <code>VWPhysicalAction</code> is an ancestor class to all the physical actions, while <code>VWCommunicativeAction</code> is an ancestor class to all the communicative actions.</p>

## Physical Actions

- <p align="justify"><code>VWMoveAction</code>: available to both <code>VWCleaningAgent</code>, and <code>VWUser</code>. It moves the <code>VWActor</code> from its current <code>VWLocation</code> to the adjacent one in the <code>forward</code> direction with respect to the <code>VWActor</code>'s current <code>VWOrientation</code>. This <code>VWAction</code> is <code>impossible</code> (and therefore will not be performed) if the <code>VWLocation</code> ahead is already occupied by another <code>VWActor</code> or does not exist (i.e., it is out-of-bounds). It may result in a <code>failure</code> if two different <code>VWActor</code> instances attempt to move to the same (previously <code>VWActor</code>-less) <code>VWLocation</code>.</p>
- <p align="justify"><code>VWTurnAction(direction: VWDirection)</code>: available to both <code>VWCleaningAgent</code>, and <code>VWUser</code>. It turns the <code>VWActor</code> as specified by the parameter <code>direction</code>. Such <code>VWDirection</code> may only be one of <code>VWDirection.right</code> and <code>VWDirection.left</code>.</p>
- <p align="justify"><code>VWCleanAction()</code>: available only to <code>VWCleaningAgent</code>. It cleans a compatible piece of <code>VWDirt</code> that currently resides at the <code>VWCleaningAgent</code>'s curent <code>VWLocation</code>. A compatible <code>VWDirt</code> always exhibits a compatible <code>VWColour</code> (<code>orange</code> for an <code>orange</code> <code>VWCleaningAgent</code>, <code>green</code> for a <code>green</code> <code>VWCleaningAgent</code> and both <code>orange</code> and <code>green</code> for a <code>white</code> <code>VWCleaningAgent</code>). This <code>VWAction</code> is <code>impossible</code> (and, therefore, will not be performed) if there is no <code>VWDirt</code> on the agent's <code>VWLocation</code> or if the <code>VWDirt</code> is not compatible.</p>
- <p align="justify"><code>VWDropAction()</code>: available only to <code>VWUSer</code>. It drops a random piace of <code>VWDirt</code> on the <code>VWUser</code>'s current <code>VWLocation</code>. This <code>VWAction</code> is <code>impossible</code> (and, therefore, will not be performed) if there is already a piece of <code>VWDirt</code> on the <code>VWUser</code>'s current <code>VWLocation</code>,.</p>
- <p align="justify"><code>VWIdleAction()</code>: available to both <code>VWCleaningAgent</code>, and <code>VWUser</code>. It makes no changes to the environment state - it is the do-nothing <code>VWAction</code>.</p>

## Code example with physical actions only

```python
# Imports are omitted in this example.

@override
def decide(self) -> Iterable[VWAction]:
    # Assuming the method `__can_move_ahead()` is defined somewhere.
    if self.__can_move_ahead():
        return [VWMoveAction()]
    # Assuming the method `__left_free()` is defined somewhere.
    elif self.__left_free():
        return [VWTurnAction(direction=VWDirection.left)]
    # Assuming the method `__right_free()` is defined somewhere.
    elif self.__right_free():
        return [VWTurnAction(direction=VWDirection.right)]
    else:
        return [VWIdleAction()]
```

## Communicative Actions

- <p align="justify"><code>VWSpeakAction(message: MessageContentType, recipients: Iterable[str], sender_id: str)</code>: it sends a <code>BccMessage</code> wrapping the content of <code>message</code> to one or more <code>VWActor</code> instances within the <code>VWEnvironment</code>. It requires a set of recipient IDs and some content. If <code>recipients</code> is an empty <code>List</code>, the message will be broadcasted to each <code>VWActor</code> in the <code>VWEnvironemnt</code> whose ID does not match the sender's ID.</p>
- <p align="justify"><code>VWBroadcastAction(message: MessageContentType, sender_id: str)</code>: equivalent to a <code>VWSpeakAction</code> with an empty <code>List</code> of recipients.</p>

### Message content
<p align="justify">
<code>MessageContentType</code> is a type alias for a <code>Union</code> of the following:</p>

- <p align="justify"><code>MessageContentSimpleType</code></p>
- <p align="justify"><code>bytes</code></p>
- <p align="justify">A <code>list</code> of <code>MessageContentType</code> elements</p>
- <p align="justify">A <code>dict</code> from <code>MessageContentSimpleType</code> keys to <code>MessageContentType</code> elements</p>

<p align="justify">
<code>MessageContentSimpleType</code> is a type alias for a <code>Union</code> of the following:</p>

- <p align="justify"><code>int</code></p>
- <p align="justify"><code>float</code></p>
- <p align="justify"><code>str</code></p>
- <p align="justify"><code>bool</code></p>

<p align="justify">The definition of <code>MessageContentType</code> is intentionally recursive, in order to allow for complex messages.</p>

### Multiple actions per cycle
<p align="justify">
An agent is able to send a single <code>BccMessage</code> (with 1 or more recipients) per cycle (via <code>VWSpeakAction</code> or <code>VWBroadcastAction</code>), and perform a single physical <code>VWAction</code> (any other action) per cycle. An example of the <code>decide()</code> method is given below.</p>

## Code example with communicative actions only

```python
# Imports are omitted in this example.

@override
def decide(self) -> Iterable[VWAction]:
    # Assuming `self.__is_dirty()` is defined somewhere.
    if self.__is_dirty(coord=VWCoord(1,3)):
        # The IDs of other agents must be discovered via `VWObservation`. The ones below are just placeholders (i.e, this example won't work like this).
        return [VWSpeakAction(message=f"Location {VWCoord(1,3)} has {VWColour.Orange} dirt on it.", recipients=["Agent1", "Agent2"], sender_id=self.get_own_id())]
    else:
        return [VWBroadcastAction(message="Hello World!", sender_id=self.get_own_id())]
```

## Code example combining physical and communicative actions

```python
# Imports are omitted in this example.

@override
def decide(self) -> Iterable[VWAction]:
    # Assuming the method `__should_clean()` is defined somewhere.
    if self.__should_clean():
        # One physical and one communicative action at most.
        return [VWCleanAction(), VWBroadcastAction(message=f"I am going to clean some dirt at {VWCoord(2,4)}.", sender_id=self.get_own_id())]
    # Assuming the method `__should_move()` is defined somewhere.
    elif self.__should_move():
        return [VWMoveAction()]
    # Assuming the method `__should_turn_left()` is defined somewhere.
    elif self.__should_turn_left():
        return [VWTurnAction(direction=VWDirection.left)]
    else:
        return [VWIdleAction()]
```

## Effort

<p align="justify">
Each kind of <code>VWAction</code> has an associated <code>VWActionEffort</code>. The system assigns by default a value of <code>1</code> to the <code>VWActionEffort</code> of each kind of <code>VWAction</code>. It is possible to override the default <code>VWActionEffort</code> value for one or more kinds of <code>VWAction</code> via the <code>efforts</code> argument of the <code>run()</code> method (see <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/Tips#additional-arguments-of-run">here</a>).</p>

<p align="justify">
The <code>VWActionEffort</code> of each <code>VWAction</code> that is attempted by a certain <code>VWCleaningAgent</code> throughout the simulation is added to a counter that starts at <code>0</code>. The current value of such counter for that specific <code>VWCleaningAgent</code>, can be accessed by the <code>VWActorMindSurrogate</code> (or sub-classes) assigned to that <code>VWCleaningAgent</code> via <code>get_effort()</code>.</p>