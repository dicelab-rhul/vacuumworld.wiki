# Perceptions

<p align="justify">
At the beginning of each environment cycle an agent agent will <code>perceive()</code> something. Every perception is made by an <code>VWObservation</code> and an <code>Iterable[BccMessage]</code>. Both of them are automatically stored by the platform.</p>

## General <code>VWActorMindSurrogate</code> API

- <p align="justify"><code>self.get_own_appearance()</code>: returns the <code>VWActorAppearance</code> of the <code>VWActor</code> this surrogate mind if part of.</p>
- <p align="justify"><code>self.get_own_id()</code>: returns the <code>str</code> ID of the <code>VWActor</code> this surrogate mind if part of.</p>
- <p align="justify"><code>self.get_own_colour()</code>: returns the <code>VWColour</code> of the <code>VWActor</code> this surrogate mind is part of.</p>
- <p align="justify"><code>self.get_own_orientation()</code>: returns the <code>VWOrientation</code> of the <code>VWActor</code> this surrogate mind is part of.</p>
- <p align="justify"><code>self.get_own_position()</code>: returns the <code>VWCoord</code> of the <code>VWLocation</code> where the <code>VWactor</code> this surrogate mind is part of resides at.</p>
- <p align="justify"><code>self.get_latest_observation()</code>: returns the latest <code>VWObservation</code> perceived by the <code>VWActor</code> this surrogate mind is part of.</p>
- <p align="justify"><code>self.get_latest_received_messages()</code>: returns the latest <code>Iterable[BccMessage]</code> perceived by the <code>VWActor</code> this surrogate mind is part of.</p>
- <p align="justify"><code>self.get_effort()</code>: returns an <code>int</code> value representing the cumulative effort for the <code>VWActor</code> this surrogate mind is part of since the beginning of the simulation.</p>

## Perception type 1: `VWObservation`

<p align="justify">
A <code>VWActor</code> can only observe at most a 3x2, or 2x3 area (depending on its position, and <code>VWOrientation</code>), as highlighted in the figure below:</p>

<div align="center">
<img src="https://github.com/dicelab-rhul/vacuumworld/blob/main/vacuumworld/res/meta-imgs/grid_with_perception_range.png"></img>
<p>The area that is observable by <code>VWActor</code>s is highlighted in grey.</p>
</div>

<p align="justify">
<b>IMPORTANT</b>: do not assume a <code>VWActor</code> is always able to observe a 3x2 or 2x3 area! Think what happens when a <code>VWActor</code> is close to an edge or a corner of the <code>VWEnvironment</code>.</p>

### Wall API

<p align="justify">See <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/Wall">Wall API</a>. Use this API for everything related to the borders of the grid (e.g., grid size, walls, etc.)</p>

### `VWObservation` API 

<p align="Justify">
Suppose a <code>VWObservation</code> named <code>observation</code>:</p>

- <p align="justify"><code>observation.get_forward()</code>: returns a <code>PyOptional</code> wrapping the <code>VWLocation</code> in front of the <code>VWActor</code>, or an empty <code>PyOptional</code> if there is no <code>VWLocation</code> at that position.</p>
- <p align="justify"><code>observation.get_left()</code>: returns a <code>PyOptional</code> wrapping the <code>VWLocation</code> to the left of the <code>VWActor</code>, or an empty <code>PyOptional</code> if there is no <code>VWLocation</code> at that position.</p>
- <p align="justify"><code>observation.get_right()</code>:returns a <code>PyOptional</code> wrapping the <code>VWLocation</code> to the right of the <code>VWActor</code>, or an empty <code>PyOptional</code> if there is no <code>VWLocation</code> at that position.</p>
- <p align="justify"><code>observation.get_forwardleft()</code>: returns a <code>PyOptional</code> wrapping the <code>VWLocation</code> to the forward-left of the <code>VWActor</code>, or an empty <code>PyOptional</code> if there is no <code>VWLocation</code> at that position.</p>
- <p align="justify"><code>observation.get_forwardright()</code>: returns a <code>PyOptional</code> wrapping the <code>VWLocation</code> to the forward-right of the <code>VWActor</code>'s view, or an empty <code>PyOptional</code> if there is no <code>VWLocation</code> at that position.</p>
- <p align="justify"><code>observation.get_center()</code>: returns a <code>PyOptional</code> wrapping the <code>VWLocation</code> at the center of the <code>VWActor</code>'s view, or an empty <code>PyOptional</code> if there is no <code>VWLocation</code> at that position.</p>
- <p align="justify"><code>observation.is_empty()</code>: <code>True</code> if the <code>observation</code> does not contain any <code>VWLocation</code>, <code>False</code> otherwise.</p>
- <p align="justify"><code>observation.get_latest_actions_results()</code>: returns a <code>List</code> of the results of each <code>VWAction</code> that was attempted by the <code>VWActor</code> during the last cycle. Each result is represented by a <code>Tuple[Type[VWAction], ActionResult]</code>, so to preserve both the order of attempt, and the mapping between the kind of <code>VWAction</code> and its <code>ActionResult</code>.</p>
- <p align="justify"><code>observation.get_latest_actions_outcomes_as_dict()</code>: returns a <code>Dict</code> mapping each kind of <code>VWAction</code> that was attempted by the <code>VWActor</code> during the last cycle to its <code>List[ActionOutcome]</code>. The attempt order is not preserved in general, because the returned <code>Dict</code> exhibits no particular ordering for the keys.</p>

<p align="justify">
<b>IMPORTANT</b>: the concepts of left, right, forward/ahead, backward/behind, forward-left, and forward-right, as well as <code>VWDirection.left</code>, and <code>VWDirection.right</code> are all relative to the <code>VWOrientation</code> of the observing <code>VWActor</code>.</p>

<p align="justify">
<b>IMPORTANT</b>: whenever the return value of a method is a <code>PyOptional</code>, you should check that it is not <code>empty</code> before calling any of its API methods. Failure to do so could result in a <code>ValueError</code>. A complete guide to <code>PyOptional</code> can be found <a href="https://pypi.org/project/pyjoptional/">here</a>.</p>

<p align="justify">
Additionally, an <code>VWObservation</code> exposes a wall API fully described <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/Wall#wall-api-for-vwobservation">here</a>.</p>

### `VWLocation` API

<p align="Justify">
Suppose a <code>VWLocation</code> named <code>location</code>:</p>

- <p align="justify"><code>location.get_coord()</code>: returns the <code>VWCoord</code> (essentially a wrapper for a pair of (x,y) coordinates) of the <code>VWLocation</code>.</p>
- <p align="justify"><code>location.has_actor()</code>: returns whether or not this <code>VWLocation</code> has a <code>VWActor</code> in it, i.e., whether or not this <code>VWLocation</code> contains a <code>VWActorAppearance</code>.</p>
- <p align="justify"><code>location.has_cleaning_agent()</code>: returns whether or not this <code>VWLocation</code> has a <code>VWCleaningAgent</code> in it, i.e., whether or not this <code>VWLocation</code> contains the <code>VWActorAppearance</code> of a <code>VWCleaningAgent</code>.</p>
- <p align="justify"><code>location.has_user()</code>: returns whether or not this <code>VWLocation</code> has a <code>VWUser</code> in it, i.e., whether or not this <code>VWLocation</code> contains a <code>VWActorAppearance</code> of a <code>VWUser</code>.</p>
- <p align="justify"><code>location.get_actor_appearance()</code>: returns a <code>PyOptional</code> wrapping the <code>VWActorAppearance</code> of the <code>VWActor</code> who is at this <code>VWLocation</code>, if any. Otherwise, returns an empty <code>PyOptional</code>.</p>
- <p align="justify"><code>location.has_dirt()</code>: returns whether or not this <code>VWLocation</code> has a <code>VWDirt</code> in it, i.e., whether or not this <code>VWLocation</code> contains a <code>VWDirtAppearance</code>.</p>
- <p align="justify"><code>location.get_dirt_appearance()</code>: returns a <code>PyOptional</code> wrapping the <code>VWDirtAppearance</code> of the <code>VWDirt</code> which is at this <code>VWLocation</code>, if any. Otherwise, returns an empty <code>PyOptional</code>.</p>
- <p align="justify"><code>location.is_edge()</code>: returns <code>True</code> if the <code>VWLocation</code> is an edge of the grid, <code>False</code> otherwise.</p>
- <p align="justify"><code>location.get_get_wall_info()</code>: returns a <code>Dict[VWOrientation, bool]</code> encoding whether or not the <code>VWLocation</code> contains walls on each cardinal point. This method is part of the wall API fully described <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/Wall#wall-api-for-vwlocation">here</a>.</p>

<p align="justify">
<b>IMPORTANT</b>: whenever the return value of a method is a <code>PyOptional</code>, you should check that it is not <code>empty</code> before calling any of its API methods. Failure to do so could result in a <code>ValueError</code>. A complete guide to <code>PyOptional</code> can be found <a href="https://pypi.org/project/pyjoptional/">here</a>.</p>

### `VWCoord` API
<p align="justify">
It is possible to access the <code>x</code> and <code>y</code> values from a <code>VWCoord</code> object using the exposed API methods. Suppose a <code>VWCoord</code> named <code>coordinate</code>:</p>

- <p align="justify"><code>coordinate.get_x()</code>: an <code>int</code> representing the <code>x</code> coordinate.</p>
- <p align="justify"><code>coordinate.get_y()</code>: an <code>int</code> representing the <code>y</code> coordinate.</p>

### `VWActorAppearance` API

<p align="justify">
Suppose a <code>VWActor</code> named <code>actor</code>:</p>

- <p align="justify"><code>actor.get_id()</code>: the unique identifier of a <code>VWActor</code>. A <code>VWActor</code> can send messages to another <code>VWActor</code> only if it knows its ID.</p>
- <p align="justify"><code>actor.get_colour()</code>: the <code>VWColour</code> of a <code>VWActor</code>. For a <code>VWCleaningAgent</code> (i.e., <code>VWColour.green</code>, <code>VWColour.orange</code>, <code>VWColour.white</code>), this determines what kind of <code>VWDirt</code> it can clean. A <code>VWColour.white</code> <code>VWCleaningAgent</code> can clean any <code>VWDirt</code>. Each <code>VWUser</code>, on the other hand, exhibits <code>VWColour.user</code>.</p>
- <p align="justify"><code>actor.get_orientation()</code>: the <code>VWOrientation</code> of a <code>VWActor</code> as a cardinal direction (<code>VWOrientation.north</code>, <code>VWOrientation.east</code>, <code>VWOrientation.south</code>, <code>VWOrientation.west</code>).</p>

### `VWDirtAppearance` API

<p align="justify">
Suppose a <code>VWDirtAppearance</code> named <code>dirt</code>:</p>

- <p align="justify"><code>dirt.get_colour()</code>: the <code>VWColour</code> of a <code>VWDirt</code>. VacuumWorld only features pieces of <code>VWDirt</code> exhibiting <code>VWColour.green</code> and <code>VWColour.orange</code>.</p>

### `VWOrientation` API

<p align="justify">
The values in the <code>VWOrientation</code> enum can also be accessed (in orther to compare them with an <code>VWOrientation</code> object) using the dot notation:</p>

- `VWOrientation.north`
- `VWOrientation.east`
- `VWOrientation.south`
- `VWOrientation.west`

<p align="justify">
Additionally, <code>VWOrientation</code> objects expose an API of convenience methods. Suppose a <code>VWOrientation</code> named <code>orientation</code>:</p>

- <p align="justify"><code>orientation.get_left()</code>: returns the <code>VWOrientation</code> to the <code>left</code> of <code>orientation</code>.</p>
- <p align="justify"><code>orientation.get_right()</code>: returns the <code>VWOrientation</code> to the <code>right</code> of <code>orientation</code>.</p>
- <p align="justify"><code>orientation.get(direction: VWDirection)</code>: returns the <code>VWOrientation</code> to the <code>left</code> or <code>right</code> of <code>orientation</code>, depending on the value of <code>direction</code>.</p>
- <p align="justify"><code>orientation.get_opposite()</code>: returns the <code>VWOrientation</code> opposite to <code>orientation</code>.</p>

<p align="justify">
Their meaning is self-explanatory. Just note that, while the <code>VWDirection</code> an actor is facing is relative to its <code>VWOrientation</code>, its <code>VWOrientation</code> is absolute.</p>

## Perception type 2: <code>Iterable[BccMessage]</code>

<p align="justify">
The other type of perception to discuss consists of messages (i.e., <code>BccMessage</code> objects). A <code>BccMessage</code> is a bundle that contains data and metadata of a specific <code>VWActor</code> communication that happened via <code>VWSpeakAction</code> or <code>VWBroadcastAction</code>.</p>

<p align="justify">
Each <code>VWActor</code> can receive more than one <code>BccMessage</code> per cycle. Therefore, the related perception consists of an <code>Iterable</code>.</p>

<p align="justify">
Each <code>BccMessage</code> has two attributes which can be accessed with dot notation.</p>

### `BccMessage` API

<p align="justify">
Suppose a <code>BccMessage</code> named <code>message</code>:</p>

- <p align="justify"><code>message.get_sender_id()</code>: the ID of the <code>VWActor</code> who sent the <code>BccMessage</code>.</p>
- <p align="justify"><code>message.get_content()</code>: the <code>BccMessage</code> content as a <code>MessageContentType</code> object.</p>

<p align="justify">
In particular, <code>MessageContentType</code> is a type alias for a <code>Union</code> of the following:</p>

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

## Code Example

<p align="justify">
A <code>VWActor</code> may receive many messages in a single cycle, but will only ever receive a single <code>VWObservation</code>.

```python
# Imports are omitted in this example

@override
def revise(self):
    # You should probably do something with the observation.
    self.get_latest_observation().get_center().if_present(lambda l: print(f"Center: {l}"))
    self.get_latest_observation().get_left().if_present(lambda l: print(f"Left: {l}"))
    self.get_latest_observation().get_right().if_present(lambda l: print(f"Right: {l}"))
    self.get_latest_observation().get_forward().if_present(lambda l: print(f"Forward: {l}"))
    self.get_latest_observation().get_forwardleft().if_present(lambda l: print(f"Forward-Left: {l}"))
    self.get_latest_observation().get_forwardright().if_present(lambda l: print(f"Forward-Right: {l}"))

    # You should probably do something with the messages.
    for message in self.get_latest_received_messages():
        print(message.get_sender_id())
        print(message.get_content())
# ...
```

<p align="justify">Be sure to familiarise yourself with the perception API, you will be using it a lot!</p>