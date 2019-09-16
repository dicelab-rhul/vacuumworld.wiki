This overview document is intended to make you familiar with
*VacuumWorld*, the agent test-bed that we will use to study
how to implement software agents. After reading this document, should
should have an understanding of the
*VacuumWorld*environment and be comfortable beginning
development of simple agent behaviours in Python.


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
