# Perceptions

At each environment cycle an agent agent will receive a set of
perceptions. Each perception is received through one of the agents
sensors. Perceptions are given to the `revise` method as an
argument for processing in the agents mind. An agent can only see in a
`2 * 3` area as indicated in figure
[3](#fig:perceptiongrid){reference-type="ref"
reference="fig:perceptiongrid"}. The perception API is outlined below.

![Agents perceive a `2 * 3` or `3 * 2` area as indicated by
the grey locations. The origin of the grid is in the top left as
indicated by `(0,0)`. The cardinal directions are given in the top
right.[]{label="fig:perceptiongrid"}](figs/grid-2.png){#fig:perceptiongrid
width="50%"}

Perceptions take two types, the first to be discussed is
`observation`:

-   `observation.center` the center `location`

-   `observation.left` the left `location`

-   `observation.right` the right `location`

-   `observation.forward` the forward
    `location`

-   `observation.forwardleft` the forward left
    `location`

-   `observation.forwardright` the forward right
    `location`

`observation` is iterable, iteration over an
`observation` will yield each valid `location`
(locations that are out of bounds will not appear). Directions
(`left`, `right` etc) are relative to the
agents current orientation. Each field in `observation`
(e.g. `center`, `left`, \...) is a
`location`:

-   `location.coordinate` the `coordinate` of
    the `location` `(x,y)`

-   `location.agent` the `agent` in the
    `location` (or `None` if no
    `agent` is present)

-   `location.dirt` the `dirt` in the
    `location` (or `None` if no
    `dirt` is present)

A location will be `None` if it is out of bounds. You
should check this (e.g. `if location.forward: \...`) before
accessing any fields to avoid exceptions. Coordinate `x`
and `y` can be accessed as follows:

-   `coordinate.x`

-   `coordinate.y`

An `agent` has the following fields:

-   `agent.name` the name of an `agent` it is
    unique identifier. An agents name is required to send a message to
    it, see section [5](#sec:actions){reference-type="ref"
    reference="sec:actions"}.

-   `agent.colour` the `colour` of an
    `agent`.

-   `agent.orientation` the `orientation` of
    an `agent`.

A `dirt` has the following fields:

-   `dirt.name` the name of a `dirt` it is a
    unique identifier. This information may be useful for keeping track
    of `dirt` in the grid.

-   `dirt.colour` the `colour` of a
    `dirt`.

The fields in `orientation` and `colour` are
constants defined in `vwc.orientation` and
`vwc.colour` respectively, they can be accessed as follows:

-   `orientation.north`

-   `orientation.east`

-   `orientation.south`

-   `orientation.west`

-   `colour.green` colour of a cleaning
    `agent` or `dirt`.

-   `colour.orange` colour of a cleaning
    `agent` or `dirt`.

-   `colour.white` colour of a cleaning
    `agent`.

-   `colour.user` colour of a user `agent`.

accessing them in this way allows easy comparisons (e.g. `agent.colour
== colour.white`).

The second type of perception is a `message`:

-   `message.sender` the name of the `agent`
    who sent the `message`.

-   `message.content` the `message` content,
    message content is always a `string`,
    `int` or `float`.

an agent may receive many `message` perceptions in a single
cycle but will only ever receive a single `observation`
perception. An example `revise` method is given below:

```python
from vacuumworld.vwc import colour, orientation

def revise(self, observation, messages):
    for location in observation: #iterate over an observation
        if location.agent: #if there is an agent at a given location
            print('Agent', self.name, 'has met:', location.agent.name) 
            if location.agent.colour == colour.white:
                ... #replace with belief revision
    for message in messages: #iterate over 0 or more messages
        #replace with belief revision
        print('Message:', message.content, 'from:', message.sender)
```
