This overview document is intended to make you familiar with
*VacuumWorld*, the agent test-bed that we will use to study
how to implement software agents. After reading this document, should
should have an understanding of the
*VacuumWorld*environment and be comfortable beginning
development of simple agent behaviours in Python.

Teleoreactive Agents {#sec:teleoreactive}
====================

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

Tips, Tricks and Additional Options {#sec:tips}
===================================

*vacuumworld.run*
------------------------------

There are a number of additional arguments that can be passed when
running vacuumworld to make your life easier.

-   *skip*: *True* will skip the initial
    screen and take you directly to the main simulation screen. This
    saves you having to click *start*! **default:**
    *False*.

-   *play*: *True* will automatically start
    the simulation on run. Must be used in conjunction with
    *load*. **default:** *False*.

-   *load*: The name of file you wish to load. **default**:
    *None*.

-   *speed*: `[0-1]` sets the simulation speed, 0 = slow, 1
    = fast. **default:** 0.

**Example:** [vacuumworld.run(MyMind(), skip=True, load='mygrid.vw',
play=True)]{.sans-serif} will automatically start a saved configuration
with the specified mind.\
**IMPORTANT:** additional parameters will be ignored during marking.

Python
======

If you are a Python guru don't bother reading this section, otherwise we
have provided some useful Pythonic tips.

The \* operator
---------------

Looking at the signature of the speak action: [action.speak(message,
\*recipients]{.sans-serif} we spot the *\** operator.
*\** means we can supply 0 or more arguments to our
function. This can be done in one of two ways:

-   *action.speak('hello', name\_1, name\_2)*

-   *action.speak('hello', \*\[name\_1, name\_2\])*

**Remember:** passing no recipients will broadcast the message to all
agents! *action.speak('hello')*

Reporting Issues
================

In the unlikely event that you encounter a bug with
*VacuumWorld* we would be grateful if you would report this
in the [git
repository](https://github.com/dicelab-rhul/vacuumworld/issues) by
creating a new issue, before doing so please ensure that it has not
already been submitted! The repository is being monitored and we will
work quickly to resolve any problems.

[^1]: Recall that `\top` is the *true* statement.
