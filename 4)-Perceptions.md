# Perceptions

<p align="justify">
At each environment cycle an agent agent will receive a set of perceptions. Each perception is received through one of the agents sensors. Perceptions are given to the <code>revise</code> method as an argument for processing in the agents mind. An agent can only see at most in a <i> 2 x 3 </i> or <i> 3 x 2 </i> area as indicated in the figure below:</p>

<div align="center">
<img src="https://github.com/dicelab-rhul/vacuumworld/blob/master/vacuumworld/res/meta-imgs/grid_with_perception_range.png"></img>
<p>The area in which agents are able to perceive is indicated by the grey locations.</p>
</div>

**IMPORTANT**: do not assume the agent is always able to see in a 3x2 or 2x3 area! Think what happens when an agent is close to an edge or a corner of the environment.

## Observation API

<p align="justify">
An agent's perceptions for the current cycle are provided as arguments to the <code>revise</code> method. Recall the method signature <code>revise(observation: Observation, messages: List[BccMessage])</code>. Attributes of each object will be useful to the agent for future decision making, the agent should create/update its beliefs by making use of information provided by its perceptions. The attributes of each perception can be accessed via getters using <i>dot</i> notation, the perception API is outlined below (suppose an <code>Observation</code> named <code>observation</code>):
</p>

-   `observation.get_left()` an `Optional[VWLocation]` which is the left `VWLocation`, if it exists, `None` otherwise.
-   `observation.get_right()` an `Optional[VWLocation]` which is the right `VWLocation`, if it exists, `None` otherwise.
-   `observation.get_forward()` an `Optional[VWLocation]` which is the forward `VWLocation`, if it exists, `None` otherwise.
-   `observation.get_forwardleft()` an `Optional[VWLocation]` which is the forward-left `VWLocation`, if it exists, `None` otherwise.
-   `observation.get_forwardright()` an `Optional[VWLocation]` which is the forward-right `VWLocation`, if it exists, `None` otherwise.
-   `observation.get_center()` the `Optional[VWLocation]` which is the `VWLocation` at the center of the observation. Note that, despite the `Optional`, this location always exists (i.e., it is never `None`), and contains the appearance of the observing agent.


<p align="justify">
A <code>Direction</code> (<code>left</code>, <code>right</code>, <code>forward</code>, etc.) is always relative to the agent's current <code>Orientation</code>. Each attribute of an <code>Observation</code> is a <code>VWLocation</code>. Suppose a <code>VWLocation</code> named <code>location</code>:</p>

-   `location.get_coord()` the `Coord` (essentially a wrapper for a pair of (x,y) coordinates) of the `VWLocation`.
-   `location.get_actor_appearance()` the `VWActorAppearance` in the `VWLocation` (i.e., the appearance of the `VWActor` or `None` if no `VWActor` is present)
-   `location.get_dirt_appearance()` the `VWDirtAppearance` in the `VWLocation` (i.e., the appearance of the `Dirt` or `None` if no `Dirt` is present)


<p align="justify">
In the context of VacuumWorld a <code>VWActorAppearance</code> is the appearance of either a <code>VWCleaningAgent</code>, or a <code>VWUser</code>. An <code>Optional[VWLocation]</code> return value means that it will be either a <code>VWLocation</code>, or <code>None</code>. In the context of an <code>Optional[VWLocation]</code> return value from the <code>Observation</code> API (e.g., <code>get_forward()</code>), such value is <code>None</code> in the case of a non-existent location that is out of bounds (i.e. off the grid, according to its <code>Coord</code>). You should always check that any <code>Optional[VWLocation]</code> is not <code>None</code> before accessing any fields, in order to avoid exceptions.</p>

It is possible to access the `x` and `y` values from a `Coord` object using the dot notation. Suppose a `Coord` named `coordinate`:

-   `coordinate.x`
-   `coordinate.y`


<p align="justify">
An agent can perceive other actors (agents or users) in the grid if they are within range (i.e., within the <code>Observation</code>). In the same way that you cannot read the thoughts of another person but can see what they are wearing, agents can only see the appearance of other actors. The <code>VWActorAppearance</code> has the certain important attributes that are accessible via getters. Suppose a <code>VWActor</code> named <code>actor</code>:</p>

-   `actor.get_id()` the unique identifier of an actor. Agents require the ID of other actors if they wish to send messages to them directly.
-   `actor.get_colour()` the `Colour` of an actor. For a cleaning agent (i.e., `Colour.green`, `Colour.orange`, `Colour.white`), this determines what kind of dirt the agent can clean. A white agent can clean any dirt. Users, on the other hand, exhibit `Colour.user`.
-   `actor.get_orientation()` the `Orientation` of an actor as a cardinal direction (`north`, `east`, `south`, `west`).

Similarly, agents can see the `VWDirtAppearance` of `Dirt`. Suppose a `Dirt` named `dirt`:

-   `dirt.get_colour()` the `Colour` of a `Dirt`. VacuumWorld only features dirts exhibiting `Colour.green` and `Colour.orange`.

The values in the `Orientation` enum can also be accessed (in orther to compare them with an Orientation object) using the dot notation:
-   `Orientation.north`
-   `Orientation.east`
-   `Orientation.south`
-   `Orientation.west`


<p align="justify">
Their meaning is self-explanatory. Just note that, while the <code>Direction</code> an actor is facing is relative to its <code>Orientation</code>, its <code>Orientation</code> is absolute.</p>

## Message API

<p align="justify">
The next type of perception to discuss are messages (i.e., <code>BccMessage</code> objects). Messages can be sent by agents to one-another via <code>VWSpeakAction</code> and <code>VWBroadcastAction</code>. A list of the most recent messages received by the agent is provided to <code>revise</code>  as the <code>messages</code> parameter. Messages have two attributes which can be accessed with dot notation. Suppose a <code>BccMessage</code> named <code>message</code>:</p>

-   `message.get_sender_id()` the ID of the agent who sent the message.
-   `message.get_content()` the message content, which can be any of the following: `Union[int, float, str, list, tuple, dict]`.

<p align="justify">
an agent may receive many messages in a single cycle but will only ever receive a single <code>Observation</code>. An example <code>revise</code> method is given below.</p>

## Code Example

```python
# ...

def revise(observation, messages):
    # You should probably do something with the observation.
    print(observation.get_center())
    print(observation.get_forward())
    print(observation.get_left())
    print(observation.get_right())
    print(observation.get_forwardleft())
    print(observation.get_forwardright())

    # You should probably do something with the messages.
    for message in messages:
        print(message.get_sender_id())
        print(message.get_content())
# ...
```

Be sure to familiarise yourself with the perception API, you will be using it a lot!