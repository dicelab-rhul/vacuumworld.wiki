# Teleoreactive Programming


<p align="justify">
This sections briefly discusses the teleoreactivity (see the <a href="https://arxiv.org/pdf/cs/9401101.pdf">original paper</a>) as a paradigm for developing decision making procedures. We encourage you to follow this paradigm when developing your own agents as it is quite straight forward to implement and can lead to very complex and adaptive behaviours. A teleoreactive agent is a purely reactive agent, it uses a set of condition-action rules to make decisions.</p>


- <p align="justify">A TR program is a set of condition-action rules of the following form (adapted to VacuumWorld):</p>
<p align="center">
<b>C<sub>1</sub> &#8594; a<sub>1</sub></b><br/>
<b>C<sub>2</sub> &#8594; a<sub>2</sub></b><br/>
<b>.</b><br/>
<b>.</b><br/>
<b>.</b><br/>
<b>C<sub>k</sub> &#8594; a<sub>k</sub></b><br/>
<b>T &#8594; a<sub>n</sub></b>
</p>

- <p align="justify"><b>C<sub>i</sub></b> is a set of conditions that if satisfied trigger action execution.</p>

- <p align="justify"><b>a<sub>i</sub></b> is an <code>Iterable[VWAction]</code> selected for execution or a sub-goal.</p>

- <p align="justify">Rules are partially ordered according to specificity; the most specific rule that succeeds selects the action to perform next.</p>

- <p align="justify">The default rule <b>T &#8594; a<sub>n</sub></b> will always succeed, if none of the previous ones did.</p>

- <p align="justify">Goals and sub-goals correspond to evaluating sets of condition-action rules, i.e., they are themselves a TR program.</p>

- <p align="justify">Goals/Rules may be evaluated asynchronously, allowing different actuators to attempt actions simultaneously (useful for robotics!).</p>


## Teleoreactive Programming in Python

<p align="justify">
There is a straightforward interpretation of TR programs for most programming languages. In our case, Python:</p>

- <p align="justify">Goals are represented by methods. In our case the top level goal (TR program) is specified by <code>decide()</code>.</p>

- <p align="justify">Condition-action rules are represented by conditional and return statements.</p>

- <p align="justify">The default rule is represented by the <code>else</code> branch of an <code>if</code> statement.</p>


## Example

<p align="justify">
For VacuumWorld we update our beliefs via the <code>revise()</code> method. An example of a simple TR implementation of a <code>decide()</code> method is given below:</p>

```python
# Imports are omitted in this example.

def decide(self) -> Iterable[VWAction]:
    # Assuming the observation is stored in `self.__observation`.
    # Condition C_1.
    if not self.get_latest_observation().is_wall_immediately_ahead() and self.get_latest_observation().get_forward().or_else_raise().has_actor():
        return [VWTurnAction(direction=VWDirection.left)] # Action a_1.
    # Condition C_2.
    elif not self.get_latest_observation().is_wall_immediately_ahead():
        return [VWMoveAction()] # Action a_2.
    # Default Condition T.
    else:
        return [VWIdleAction()] # Action a_3
```

<p align="justify"><b>TASK:</b> Can you work out how this agent will behave? Can you add sub-goals to the mix?</p>