# Actions

Actions are events that cause the environment to evolve. Agents can attempt actions via their actuators. There are a number of `actions` available to a cleaning agent, each is described below:

-   `move()`: The `move` `action` moves an agent from one adjacent location to another in the direction of the agents current orientation.
-   `turn(direction)`: The `turn` `action` turns an agent as specified by the parameter `direction`. The direction may be one of `direction.right` and `direction.left`.
-   `clean()`: The `clean` `action` cleans a compatible dirt that currently resides at the agents location. A compatible dirt is one of correct `colour` (orange for orange agents, green for green agents and both orange and green for white agents). The action will fail if the dirt is not compatible.
-   `idle()`: The `idle` `action` makes no changes to the environment state - it is the do nothing `action`. 
-   `speak(content, *recipients)`: The `speak` `action` sends a `message` to another agent or group of agents. It requires a set of recipient names and some content. If the set is empty the message will be "broadcasted" to all agents.

An agent is able to send a single `message` (with 1 or more recipient) per cycle, and perform a single physical `action` per cycle. An example of the `decide` method is given below.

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

## Communication Bandwidth

Agents have a limited bandwidth with which to communicate. Any given message is limited to <b>100 characters</b>. A message can be composed of the following python built-in types: <code>str, int, bool, float, list, tuple</code>. An example message is given below:
```python
def decide(self):
    return action.speak(["green_dirts_at", (1,2), (3,4)], "A-2", "A-3")
```
This message will be sent to two agents `"A-2"` and `"A-3"`. You are left with the task of creating a suitable protocol for inter-agent communication.

Messages that are over the bandwidth 100 characters will be <b>trimmed to fit</b>. `list` and `tuple` occupy _sum(w<sub>i</sub>) + n + 1_ characters in a message, where _n_ is the number of elements and _w<sub>i</sub>_ is the size of each word in the list. This is to account for the commas and brackets used, for example a list `[a,b,c]` is of size 7. Messages will be trimmed to fit greedily, whole elements will be removed from the end of a `list` or `tuple`, characters or digits will be removed from the end of `str`, `int`, `float`. 

Some examples $A \rightarrow B$ are given below where $A$ is the original message, $\rightarrow$ is the trimming operation and $B$ is the resulting trimmed message. For simplicity the bandwidth used in the examples below is 10 characters and show how different Python data types are being treated when put in the content of a message:
\begin{itemize}
    \item \textsf{[abcdefg, abcde]} $\rightarrow$ \textsf{[abcdefg]}
    \item \textsf{1.2345678910} $\rightarrow$ \textsf{1.23456789}
    \item \textsf{(123456789012345, abc)} $\rightarrow$ \textsf{1234567890}
    \item \textsf{(abc, 123456789012345)} $\rightarrow$ \textsf{(abc)}
\end{itemize}
Although it is unlikely, that in \vw\ you will need to send more than 100 characters in the content of messages, in general you should always check that your messages fit properly before it is sent. \textsf{vwc} defines \textsf{size(message)} which you may use to check the size of your messages before sending them. In any case, a warning will be printed in the console, when trimming is triggered, so that you are aware if your agent communication misbehaves.


