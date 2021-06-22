# Teleoreactive Agents

This sections briefly discusses the teleoreactivity (see the [original paper](https://arxiv.org/pdf/cs/9401101.pdf)) as a paradigm for developing decision making procedures. We encourage you to follow this paradigm when developing your own agents as it is quite straight forward to implement and can lead to very complex and adaptive behaviours. A teleoreactive agent is a purely reactive agent, it uses a set of condition-action rules to make decisions.


-   A TR program is a set of condition-action rules of the following form

<div align="center">
<img src="https://render.githubusercontent.com/render/math?math=%5Cbegin%7Baligned%7D%0A%20%20%20%20%26amp%3B%20C_1%20%20%20%5Crightarrow%20a_1%20%5C%5C%0A%20%20%20%20%26amp%3B%20C_2%20%5Crightarrow%20a_2%20%5C%5C%20%0A%20%20%20%20%26amp%3B%20%5C%20%5C%20%5C%20%5C%20%5C%20%5C%20%5C%20%5C%20%20%5Cvdots%20%5C%5C%0A%20%20%20%20%26amp%3B%20C_k%20%5Crightarrow%20a_k%20%5C%5C%0A%20%20%20%20%26amp%3B%20%5Ctop%20%5Crightarrow%20a_n%0A%5Cend%7Baligned%7D&mode=display" width=100> </img>
</div>

-  <img src="https://render.githubusercontent.com/render/math?math=C_i&mode=inline" height=18> </img> is a set of conditions that if satisfied trigger action execution.

-  <img src="https://render.githubusercontent.com/render/math?math=a_i&mode=inline" height=16> </img> is an atomic action selected for execution or a sub-goal.

-   Rules are partially ordered according to specificity; the most
    specific rule that succeeds selects the action to perform next.

-   The default rule <img src="https://render.githubusercontent.com/render/math?math=%5Ctop%20%5Crightarrow%20a_n&mode=inline" height=16> will always succeed.

-   Goals and sub-goals correspond to evaluating sets of
    condition-action rules i.e. they are themselves a TR program.

-   Goals/Rules may be evaluated asynchronously, allowing different
    actuators to attempt actions simultaneously (useful for robotics!).

There is a straightforward interpretation of TR programs for most
programming languages. In our case, Python:

-   Goals are represented by methods. In our case the top level goal (TR program) is specified by `decide`,

-   Condition-action rules are represented by conditional and return statements.

-   The default rule is represented by the `else` branch of an `if` statement, or by the `default` branch of a `switch` statement.

For Vacuum World we update our beliefs via the review method. An example of a simple TR agent is given below:

```python
    import vacuumworld
    from vacuumworld.vwc import action, direction

    class MyMind:

        def decide(self):
            if self.observation.forward and self.observation.forward.agent: # most specific
                return action.turn(direction.left) #action a_1
            elif self.observation.forward: # less specific 
                return action.move() # action a_2
            else: # default rule
                return action.idle() # action a_3
            
        def revise(self, observation, messages):
            self.observation = observation
            # more belief revision

    vacuumworld.run(MyMind())
```

**TASK:** Can you work out how this agent will behave? why not try
it out and see if you are correct. Can you add sub-goals to the mix?