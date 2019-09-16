# Actions

`actions` are events that make the state of the environment
change over time. There a number of `actions` available to
a cleaning agent, each is described below:

-   `move()`: The `move`
    `action` moves an agent from one grid location to
    another one step in the direction of the agents current orientation.

-   `turn(direction)`: The `turn`
    `action` turns an agent as specified by the parameter
    `direction` - `direction.right` and
    `direction.left`.

-   `clean()`: The `clean`
    `action` cleans a compatible dirt. The
    `dirt`must be in the same `location`as the
    `agent`and be of the correct
    `colour`otherwise the `action`will have no
    effect.

-   `idle()`: The `idle`
    `action` makes no changes to the environment state - it
    is the do nothing `action`.

-   `speak(content, *recipients)`: The
    `speak` `action` sends a
    `message` to another `agent`. It requires
    a set of recipient names and some content. If the set is empty the
    message will be ``broadcasted`` to all agents.

An agent is able to send a single `message` (with 1 or more
recipient) per cycle, and perform single physical
`action` per cycle. An example of the `do` and
`speak` methods is given below:

```python
from vacuumworld.vwc import action, direction

def do(self):
    if self.should_clean: # a belief that the agent has
        return action.clean()
    elif self.should_move:
        return action.move()
    elif self.should_turn_left:
        return action.turn(direction.left)
    else:
        return action.idle()
        
def speak(self):
    # send a message to all agents in self.other_agent_names
    return action.speak('Hello!', `self.agent_names)
    # or action.speak('Hello!', self.agent_1, self.agent_2)
    
def revise(self, observation, messages):
    # ...
```

Actions are defined in the `vwc`
(`VacuumWorldConstants`) package, simply import it as above
to access them.
