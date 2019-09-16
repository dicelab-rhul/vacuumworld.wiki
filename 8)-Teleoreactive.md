# Teleoreactive Agents

This sections briefly discusses the teleoreactivity [@Nilsson1994] as a
paradigm for developing decision making procedures. We encourage you to
follow this paradigm when developing your own agents as it is quite
straight forward to implement and can lead to very complex and adaptive
behaviours. A teleoreactive agent is a purely reactive agent, it uses a
set of condition-action rules to make decisions.

-   A TR program is a set of condition-action rules of the form
    ``\begin{aligned}
           & C_1   \rightarrow a_1 \\
           & C_2 \rightarrow a_2 \\ 
           & \ \ \ \ \ \ \ \  \vdots \\
           & C_k \rightarrow a_k \\
           & \top \rightarrow a_n
        \end{aligned}``

-   `C_i` is a set of conditions that must be satisfied before action
    `a_i` is selected for execution.

-   Rules are partially ordered according to specificity; the most
    specific rule that succeeds selects the action to perform next.

-   If none of the `C_i` hold, the default rule `\top \rightarrow a_n`
    will always select the action `a_n`[^1].

-   An action `a_i` may be atomic or may be a sub-goal.

-   Goals and sub-goals correspond to evaluating sets of
    condition-action rules i.e. they are themselves a TR program.

-   Goals/Rules may be evaluated asynchronously, allowing different
    actuators to attempt actions simultaneously (useful for robotics!).

There is a straightforward interpretation of TR programs for most
programming languages. In our case, Python:

-   Goals are represented by methods. In our case the top level goals
    are *do* and *speak*.

-   Condition-action rules are represented by conditional and
    *return* statements.

-   The default rule `\top` is represented by the `else` branch of an
    `if` statement, or by the `default` branch of a `switch` statement.

For *VacuumWorld* we update our beliefs via the review
method. An example of a TR agent is given below:

```python
    import vacuumworld
    from vacuumworld.vwc import action, direction

    class MyMind:

        def do(self):
            if self.observation.forward and self.observation.forward.agent: # most specific
                return action.turn(direction.left) #action a_1
            elif self.observation.forward: # less specific 
                return action.move() # action a_2
            else: # default rule
                return action.idle() # action a_3
            
        def speak(self):
            pass # TR program
        
        def revise(self, observation, messages):
            self.observation = observation
            # more belief revision

    vacuumworld.run(MyMind())
```

**Question:** Can you work out how this agent will behave? why not try
it out and see if you are correct. Can you add sub-goals to the mix?

[^1]: Recall that `\top` is the *true* statement.