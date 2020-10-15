# Perceptions

<p align="justify">
At each environment cycle an agent agent will receive a set of
perceptions. Each perception is received through one of the agents
sensors. Perceptions are given to the <code>revise</code> method as an
argument for processing in the agents mind. An agent can only see in a
<i> 2 x 3 </i> or <i> 3 x 2 </i> area as indicated in the figure below:
</p>

<div align="center">
[[images/perception.png]]  
<p>
The area in which agents are able to perceive is indicated by the grey locations.
</p>
</div>
<p align="justify">
An agents perceptions for the current cycle are provided as arguments to the <code>revise</code> method. Recall the method signature <code>revise(observation, messages)</code>. Attributes of each object will be useful to the agent for future decision making, the agent should create/update its beliefs by making use of information provided by its perceptions. The attributes of each perception can be accessed using <i>dot</i> notation, the perception API is outlined below.
</p>

-   `observation.center` the center `location` (this location always contains the observing agent).
-   `observation.left` the left `location`.
-   `observation.right` the right `location`.
-   `observation.forward` the forward `location`.
-   `observation.forwardleft` the forward left `location`.
-   `observation.forwardright` the forward right `location`.

Directions (`left`, `right`, `forward`) are relative to the agents current orientation. As an alternative to dot notation, the `observation` object is iterable, iteration over an `observation` will yield each valid `location` (locations that are out of bounds will not appear). A simple example of iterating through an observation in Python:
```python
def revise(self, observation, messages):
   for location in observation:
      pass # update agents beliefs
   # or using dot notation
   observation.forward # update agents beliefs
```
Each attribute of an `observation` is a `location`. 
-   `location.coordinate` the `coordinate (x,y)` of the `location`.
-   `location.agent` the `agent` in the `location` (or `None` if no `agent` is present)
-   `location.dirt` the `dirt` in the`location` (or `None` if no `dirt` is present)

A location will be `None` if it is out of bounds (i.e. off grid). You should check this (e.g. `if location.forward:`) before accessing any fields to avoid exceptions. 

The coordinate `x` and `y` can be accessed using dot notation:
-   `coordinate.x`
-   `coordinate.y`

An agent can perceive other agents in the grid if they are within range. In the same way that you cannot read the thoughts of another person but can see what they are wearing, agents can only see the appearance of others. The appearance has the following attributes which can be accessed with dot notation.
-   `agent.name` the name of an `agent` it is unique identifier. Agents require the name of other agents if they wish to send messages to them directly.
-   `agent.colour` the `colour` of an `agent`. Remember this determines what kind of dirt the agent can clean.
-   `agent.orientation` the `orientation` of an `agent` as a cardinal direction (`north`, `east`, `south`, `west`).

Similarly, agents can see the appearance of `dirt`.
-   `dirt.name` the name of a `dirt` it is a unique identifier. This information may be useful for keeping track of `dirt` in the grid.
-   `dirt.colour` the `colour` of a `dirt`.

The fields in `orientation` and `colour` are constants defined in `vwc.orientation` and `vwc.colour` respectively, they can be accessed using dot notation.
-   `orientation.north`
-   `orientation.east`
-   `orientation.south`
-   `orientation.west`
-   `colour.green` colour of a cleaning `agent` or `dirt`.
-   `colour.orange` colour of a cleaning `agent` or `dirt`.
-   `colour.white` colour of a cleaning `agent`.
-   `colour.user` colour of a user `agent`.

accessing them in this way allows easy comparisons (e.g. `observation.forward.agent.colour == colour.white`).

That is it for `observation`, the next type of perception to discuss are `messages`. Messages can be sent by agents to one-another via the `speak` action. A list of the most messages received by the agent are provided to the `revise` method along with the `observation` as the `messages` argument. Messages have two attributes which can be accessed with dot notation.
-   `message.sender` the name of the `agent` who sent the `message`.
-   `message.content` the `message` content, message content is always a `string`, `int`, `float`, `list` or `tuple`.

an agent may receive many `message` perceptions in a single cycle but will only ever receive a single `observation`
perception. An example `revise` method is given below:

```python
from vacuumworld.vwc import colour, orientation

# ...
    # You need to discover your own ID via observation.center.agent.name
    self.body_id = "Foobar"
# ...

def revise(self, observation, messages):
    for location in observation: #iterate over an observation
        if location.agent: #if there is an agent at a given location
            print("Agent {} has met: agent {}".format(self.body_id, location.agent.name)) 
            if location.agent.colour == colour.white:
                pass # belief revision
    for message in messages: #iterate over 0 or more messages
        # belief revision
        print('Message:', message.content, 'from:', message.sender)
```

Be sure to familiarise yourself with the perception API, you will be using it a lot!