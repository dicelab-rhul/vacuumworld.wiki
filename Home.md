This overview document is intended to make you familiar with
*VacuumWorld*, the agent test-bed that we will use to study
how to implement software agents. After reading this document, should
should have an understanding of the
*VacuumWorld*environment and be comfortable beginning
development of simple agent behaviours in Python.

Capabilities of real-world vs simulated actors
==============================================

![Top and upside-down views of a cleaning robotic
agent.[]{label="fig:cleaner"}](figs/cleaner){#fig:cleaner}

Our test-bed is only a simulation model of a practical application. In a
real-world representation of *VacuumWorld* the agents are
likely to be cleaning robots, and must have a number of physical
capabilities. For instance, any type of cleaning robot (white, orange or
green) is supposed to have sensing capabilities to access the current
state of the environment, communication capabilities to send messages to
other robots, as well as receive messages from them, and physical
actuating capabilities to move around and to clean the dirt at a
location. We assume also, as shown in
Fig.[2](#fig:cleaner){reference-type="ref" reference="fig:cleaner"}(a),
a camera sensor in the front of the robot that enables it to see whether
there is dirt at a location in front of it, including the location where
it stands. Two wheels on the sides allow the robot to move forward and
turn left or right by $90\,^{\circ}$ degrees. A speaker actuator at the
back allows the robot to send messages, while a listener sensor, also at
the back, allows the robot to capture messages sent by other robots. We
assume further, as shown in Fig.[2](#fig:cleaner){reference-type="ref"
reference="fig:cleaner"}(b), underneath the robot there are another two
wheels, one in the front and another at the back, to balance it; these
smaller wheels are not fixed in one direction as the larger ones, so
that they do not cause friction when the robot turns with the large
ones. Also under the robot, there is a powerful vacuum tool that allows
the robot to collect the dirt that it sees using its camera sensor. The
user is supposed to be an uneducated human who spends time by engaging
in the anti-social behaviour of fly tipping, and wears a pair of
insulating headphones to ignore any received communication.\
\
For simplicity of the implementation, in *VacuumWorld* the
agents only approximate the assumed robotic capabilities in that there
is only one sensor for perceiving the state of the environment, one
sensor for receiving communication from other robots, an actuator for
physical actions and an actuator for communication.

Automated Decision Making {#cycle}
=========================

Each actor in the environment is organised along the lines of the agent
architecture described in [@Stefano2008], but simplified for the
purposes of this course. Actors have a *body* to situate themselves in
an environment and a *mind *that provides them with an autonomous
decision-making capability. The *mind *runs in a cycle calling the
following methods:

-   *revise*: The *revise* method changes the
    internal state of the mind, if applicable, given the perceptions of
    the agent at a specific cycle. Revise should be thought of as the
    agents ability to revise is beliefs about the environment and other
    agents. Belief revision may not be required, it is possible that an
    agent is purely reactive, acting based only on its most recent
    observation.

-   *do*: The *do* method is responsible for
    `physical` action. The returned action will be executed in the
    current environment cycle.

-   *speak*: The *speak* method is responsible
    for `communicative` action. The agent should decide on a message to
    send and where to send it. The returned action will be executed in
    the current environment cycle.

Perceptions {#sec:perceptions}
===========

At each environment cycle an agent agent will receive a set of
perceptions. Each perception is received through one of the agents
sensors. Perceptions are given to the *revise* method as an
argument for processing in the agents mind. An agent can only see in a
$2 \times 3$ area as indicated in figure
[3](#fig:perceptiongrid){reference-type="ref"
reference="fig:perceptiongrid"}. The perception API is outlined below.

![Agents perceive a $2 \times 3$ or $3 \times 2$ area as indicated by
the grey locations. The origin of the grid is in the top left as
indicated by $(0,0)$. The cardinal directions are given in the top
right.[]{label="fig:perceptiongrid"}](figs/grid-2.png){#fig:perceptiongrid
width="50%"}

Perceptions take two types, the first to be discussed is
*observation*:

-   *observation.center* the center *location*

-   *observation.left* the left *location*

-   *observation.right* the right *location*

-   *observation.forward* the forward
    *location*

-   *observation.forwardleft* the forward left
    *location*

-   *observation.forwardright* the forward right
    *location*

*observation* is iterable, iteration over an
*observation* will yield each valid *location*
(locations that are out of bounds will not appear). Directions
(*left*, *right* etc) are relative to the
agents current orientation. Each field in *observation*
(e.g. *center*, *left*, \...) is a
*location*:

-   *location.coordinate* the *coordinate* of
    the *location* *(x,y)*

-   *location.agent* the *agent* in the
    *location* (or *None* if no
    *agent* is present)

-   *location.dirt* the *dirt* in the
    *location* (or *None* if no
    *dirt* is present)

A location will be *None* if it is out of bounds. You
should check this (e.g. *if location.forward: \...*) before
accessing any fields to avoid exceptions. Coordinate *x*
and *y* can be accessed as follows:

-   *coordinate.x*

-   *coordinate.y*

An *agent* has the following fields:

-   *agent.name* the name of an *agent* it is
    unique identifier. An agents name is required to send a message to
    it, see section [5](#sec:actions){reference-type="ref"
    reference="sec:actions"}.

-   *agent.colour* the *colour* of an
    *agent*.

-   *agent.orientation* the *orientation* of
    an *agent*.

A *dirt* has the following fields:

-   *dirt.name* the name of a *dirt* it is a
    unique identifier. This information may be useful for keeping track
    of *dirt* in the grid.

-   *dirt.colour* the *colour* of a
    *dirt*.

The fields in *orientation* and *colour* are
constants defined in *vwc.orientation* and
*vwc.colour* respectively, they can be accessed as follows:

-   *orientation.north*

-   *orientation.east*

-   *orientation.south*

-   *orientation.west*

-   *colour.green* colour of a cleaning
    *agent* or *dirt*.

-   *colour.orange* colour of a cleaning
    *agent* or *dirt*.

-   *colour.white* colour of a cleaning
    *agent*.

-   *colour.user* colour of a user *agent*.

accessing them in this way allows easy comparisons (e.g. [agent.colour
== colour.white]{.sans-serif}).\
The second type of perception is a *message*:

-   *message.sender* the name of the *agent*
    who sent the *message*.

-   *message.content* the *message* content,
    message content is always a *string*,
    *int* or *float*.

an agent may receive many *message* perceptions in a single
cycle but will only ever receive a single *observation*
perception. An example *revise* method is given below:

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

Actions {#sec:actions}
=======

*actions* are events that make the state of the environment
change over time. There a number of *actions* available to
a cleaning agent, each is described below:

-   *move()*: The *move*
    *action* moves an agent from one grid location to
    another one step in the direction of the agents current orientation.

-   *turn(direction)*: The *turn*
    *action* turns an agent as specified by the parameter
    *direction* - *direction.right* and
    *direction.left*.

-   *clean()*: The *clean*
    *action* cleans a compatible dirt. The
    *dirt*must be in the same *location*as the
    *agent*and be of the correct
    *colour*otherwise the *action*will have no
    effect.

-   *idle()*: The *idle*
    *action* makes no changes to the environment state - it
    is the do nothing *action*.

-   *speak(content, \*recipients)*: The
    *speak* *action* sends a
    *message* to another *agent*. It requires
    a set of recipient names and some content. If the set is empty the
    message will be **broadcasted** to all agents.

An agent is able to send a single *message* (with 1 or more
recipient) per cycle, and perform single physical
*action* per cycle. An example of the *do* and
*speak* methods is given below:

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
    return action.speak('Hello!', *self.agent_names)
    # or action.speak('Hello!', self.agent_1, self.agent_2)
    
def revise(self, observation, messages):
    # ...
```

Actions are defined in the *vwc*
(*VacuumWorldConstants*) package, simply import it as above
to access them.

Install and Run *VacuumWorld*
==========================================

Install
-------

*VacuumWorld* requires Python $3.7+$ and a single
dependency - *pystarworlds*. *pystarworlds* is
a python based MAS develop platform developed here at RHUL by members of
DiceLab, for details you can look at the [github
repository](https://github.com/dicelab-rhul/pystarworlds/wiki), its
development is on going.

1.  **Recommended step:** Create a new virtual environment using
    virtualenv.

    -   install virtual

2.  **Recommended step:** Create a new virtual environment, using
    [conda](https://www.anaconda.com/).

    -   *conda create -n VacuumWorld python=3.7*

    -   *conda activate VacuumWorld*

    This will give you a fresh environment to work with and ensure you
    are using Python $3.7+$. **Note:** you don't have to use conda to do
    this.

3.  *VacuumWorld* is installed using the pip command:

    -   *pip install vacuumworld*

    This command will also install *pystarworlds*.

Run
---

To run *VacuumWorld* we must first create file that
contains the agent mind we want to use. The general structure of the
file is outlined below:

```python
import vacuumworld
from vacuumworld.vwc import action, direction

class MyMind:

    def do(self):
        pass #return physical actions
        
    def speak(self):
        pass #return communicative actions
    
    def revise(self, observation, messages):
        pass #belief revision

vacuumworld.run(MyMind())
```

Running this file in an IDE (e.g. *spyder*,
*vscode* or *pycharm*) or from command line
using *python mymind.py* will start
*VacuumWorld*. You will be presented with an interface
which is described in detail in the next section. **Note:** minds for
the different coloured agents can be given as: [run(white\_mind,
green\_mind, orange\_mind)]{.sans-serif}.

Interface
=========

After running *VacuumWorld* you will be presented the
following:

!*[VacuumWorld* Main
Menu](figs/main_menu.png){width=".5\\textwidth"}

[\[fig:main\_menu\]]{#fig:main_menu label="fig:main_menu"}

Press *Start* to continue to the simulation interface, see
figure [4](#fig:ui){reference-type="ref" reference="fig:ui"} below. The
simulation interface is described in detail in the subsequent sections.

!*[VacuumWorld* Simulation
Interface[]{label="fig:ui"}](figs/ui.png){#fig:ui width=".5\\textwidth"}

Agents, Dirts and Locations
---------------------------

-   *Agents* and *dirts* can be dragged with
    the mouse onto a *location*.

    -   A *location* can contain both an
        *agent* an a *dirt*,
        *dirt* will be placed behind the
        *agent*.

    -   Dragging onto an already filled *location* (e.g. an
        *agent* onto another *agent*) will
        replace the old *agent* (or *dirt*).

-   *Agents* and *dirts* can be removed by
    double clicking on their *location*.

-   Clicking on a *location* will select it.

-   An *agent* can be move rotated by selecting its
    *location* and pressing $\rightarrow$ or
    *D* to rotate clockwise and $\leftarrow$ or
    *A* to rotate anti-clockwise.

Buttons
-------

### Save, Load

To save a specific configuration, write the file name in the text box
above the save and load buttons and press save. To load a previously
saved configuration, write the file name in the text box and and press
load. See appendix [9](#sec:tips){reference-type="ref"
reference="sec:tips"} to see how to perform a quick load.

[\[fig:my\_label\]]{#fig:my_label label="fig:my_label"}

 

### Simulation Control

Details of each button in the interface is given in figure
[\[fig:buttons1\]](#fig:buttons1){reference-type="ref"
reference="fig:buttons1"}.

Additional Options and Information
----------------------------------

-   The *size* slider can be used to change the size of the
    grid, $3 \leq n \leq 13$.

-   Hovering over a location will display its coordinate. **Remember**:
    The origin $(0,0)$ is at the top left most location.

Teleoreactive Agents {#sec:teleoreactive}
====================

This sections briefly discusses the teleoreactivity [@Nilsson1994] as a
paradigm for developing decision making procedures. We encourage you to
follow this paradigm when developing your own agents as it is quite
straight forward to implement and can lead to very complex and adaptive
behaviours. A teleoreactive agent is a purely reactive agent, it uses a
set of condition-action rules to make decisions.

-   A TR program is a set of condition-action rules of the form
    $$\begin{aligned}
           & C_1   \rightarrow a_1 \\
           & C_2 \rightarrow a_2 \\ 
           & \ \ \ \ \ \ \ \  \vdots \\
           & C_k \rightarrow a_k \\
           & \top \rightarrow a_n
        \end{aligned}$$

-   $C_i$ is a set of conditions that must be satisfied before action
    $a_i$ is selected for execution.

-   Rules are partially ordered according to specificity; the most
    specific rule that succeeds selects the action to perform next.

-   If none of the $C_i$ hold, the default rule $\top \rightarrow a_n$
    will always select the action $a_n$[^1].

-   An action $a_i$ may be atomic or may be a sub-goal.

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

-   The default rule $\top$ is represented by the `else` branch of an
    `if` statement, or by the `default` branch of a `switch` statement.

For *VacuumWorld* we update our beliefs via the review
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

-   *speed*: $[0-1]$ sets the simulation speed, 0 = slow, 1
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
*VacuumWorld* we would be grateful if you would report this
in the [git
repository](https://github.com/dicelab-rhul/vacuumworld/issues) by
creating a new issue, before doing so please ensure that it has not
already been submitted! The repository is being monitored and we will
work quickly to resolve any problems.

[^1]: Recall that $\top$ is the *true* statement.
