# Actions

Actions are events that cause the environment to evolve. Agents can attempt actions via their actuators. There a number of `actions` available to a cleaning agent, each is described below:

-   `move()`: The `move` `action` moves an agent from one adjacent location to another in the direction of the agents current orientation.
-   `turn(direction)`: The `turn` `action` turns an agent as specified by the parameter `direction`. The direction may be one of `direction.right` and `direction.left`.
-   `clean()`: The `clean` `action` cleans a compatible dirt that currently resides at the agents location. A compatible dirt is one of correct `colour` (orange for orange agents, green for green agents and both orange and green for white agents). The action will fail if the dirt is not compatible.
-   `idle()`: The `idle` `action` makes no changes to the environment state - it is the do nothing `action`. 
-   `speak(content, *recipients)`: The `speak` `action` sends a `message` to another agent or group of agents. It requires a set of recipient names and some content. If the set is empty the message will be "broadcasted" to all agents.

An agent is able to send a single `message` (with 1 or more recipient) per cycle, and perform single physical `action` per cycle. An example of the `decide` method is given below.

```python
from vacuumworld.vwc import action, direction

class MyMind:

   def decide(self):
       if self.should_clean : # a belief that the agent has
           # one physical and one communicative action
           return action.clean(), action.speak("Cleaning dirt!")
       elif self.should_move:
           return action.move()
       elif self.should_turn_left:
           return action.turn(direction.left)
       else:
           return action.idle()
    
   def revise(self, observation, messages):
       ...
```

Actions are defined in the `vwc` (`VacuumWorldConstants`) package, simply import it as above to access them.
