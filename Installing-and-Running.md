# Installing and Running VacuumWorld

## How to install VacuumWorld

### Disclaimer

<p align="justify">
VacuumWorld requires <code>Python 3.9+</code> (<code>3.10.x</code> works as well) on a compatible <code>GNU/Linux OS</code>. Unfortunately, all versions of <code>Microsoft Windows</code> and <code>macOS</code> are unsupported at the moment (see <a href="https://github.com/dicelab-rhul/vacuumworld/issues/121">this issue</a>). The compatibility with any version of any other OS is currently unknown and untested.</p>

<p align="justify">
Please do <b>NOT</b> run <code>pip install vacuumworld</code>, as that command will install an obsolete and unstable version.</p>

### Step 1: create a Python Virtual Environment

#### If you have `virtualenvwrapper` installed:

<p align="justify">
Open a terminal, and input the following commands:</p>

```
mkvirtualenv vw4
workon vw4
```

#### If you do not have `virtualenvwrapper` installed, and you do not wish to (or cannot) install it:

<p align="justify">
Open a terminal, and navigate to the directory where you want the virtual environment to be located. Then, input the following commands:</p>

```
python3 -m pip install virtualenv
python3 -m venv vw4
source vw4/bin/activate
```

<p align="justify">
Whether you used <code>virtualenvwrapper</code> or not, any active virtual environment can be deactivated with <code>deactivate</code>.</p>


### Step 2: Install VacuumWorld

<p align="justify">
From a terminal, make sure that your <code>virtualenv</code> is active, i.e., you must see <code>(vw4)</code> - or whatever you called your virtualenv - before the shell name. Then, navigate to the directory where you want the VacuumWorld directory to be downloaded. From there, input the following commands:</p>

```
git clone https://github.com/dicelab-rhul/vacuumworld.git
cd vacuumworld
pip install .
```

<p align="justify">
The last command will also install the required dependencies.</p>

---

## How to update VacuumWorld

<p align="justify">
Updating VacuumWorld is as easy as executing the <code>update_vw.sh</code> script. From a terminal, make sure that your <code>virtualenv</code> is active, i.e., you must see <code>(vw4)</code> - or whatever you called your virtualenv - before the shell name. Then, navigate to the VacuumWorld directory that you cloned when you installed VacuumWorld. From there, make sure that <code>update_vw.sh</code> is executable (if not, <code>chmod 700 update_vw.sh</code> will make it executable), and input the following command:</p>

```
./update_vw.sh
```

<p align="justify">
If, on the other hand, you wish to update VacuumWorld manually without <code>update_vw.sh</code>, you can open a terminal, navigate to the cloned directory, and input the commands below. Still, please make sure that your <code>virtualenv</code> is active, i.e., you must see <code>(vw4)</code> - or whatever you called your virtualenv - before the shell name.</p>

```
git pull
pip install .
```
---

## How to run VacuumWorld

### Prerequisites

<p align="justify">
Minimally, we must create a Python file that contains the agent behaviours that you coded, and the <code>run()</code> method. Each coloured <code>VWCleaningAgent</code> that can be deployed in VacuumWorld has a <code>VWMind</code>. For it to function properly, we need to create a surrogate mind inherting from <code>VWActorMindSurrogate</code>. Each <code>VWCleaningAgent</code> of the same colour automatically shares the same surrogate. A basic example where all coloured instances of <code>VWCleaningAgent</code> use the same surrogate is shown below.</p>

```python
#!/usr/bin/env python3

from typing import Iterable, Tuple, Union, Optional

from pystarworldsturbo.common.message import BccMessage

from vacuumworld import run
from vacuumworld.model.actions.vwactions import VWAction
from vacuumworld.model.actions.vwidle_action import VWIdleAction
from vacuumworld.model.actions.vwbroadcast_action import VWBroadcastAction
from vacuumworld.model.actions.vweffort import VWActionEffort
from vacuumworld.model.actor.mind.surrogate.vwactor_mind_surrogate import VWActorMindSurrogate
from vacuumworld.common.vwobservation import VWObservation


class MyMind(VWActorMindSurrogate):
    def __init__(self) -> None:
        super(MyMind, self).__init__()

        # Add here all the attributes you need/want.

    def revise(self, observation: VWObservation, messages: Iterable[BccMessage]) -> None:
        # Do something with the observation, the messages, and the effort instead of simply storing/printing them.

        self.__observation: VWObservation = observation
        self.__latest_messages: Iterable[BccMessage] = messages
        self.__my_id: Optional[str] = self.__observation.get_observer_id()

        print("VWObservation:", self.__observation.pretty_format())
        print("Messages: {}".format([str(m) for m in self.__latest_messages]))
        print("Current effort since the beginning of the simulation: {}.".format(self.get_effort()))

    def decide(self) -> Union[VWAction, Tuple[VWAction]]:
        # Replace this trivial decision process with something meaningful.
        if self.__my_id is not None:
            return VWIdleAction(), VWBroadcastAction(message="Hello!", sender_id=self.__my_id)
        else:
            return VWIdleAction()


if __name__ == "__main__":
    run(default_mind=MyMind(), efforts=VWActionEffort.REASONABLE_EFFORTS)

```

<p align="justify">Please note that <code>run()</code> must be always wrapped with with <code>if __name__ == "__main__":</code> for the system to properly function.</p>

### Running Vacuumworld

<p align="justify">
First, make sure that your <code>virtualenv</code> is active:</p>

#### If you used <code>virtualenvwrapper</code>

<p align="justify">
Open a terminal, and run the following command (assuming the name of your <code>virtualenv</code> is <code>vw4</code>):</p>

```
workon vw4
```

#### If you did not use <code>virtualenvwrapper</code>

<p align="justify">
Open a terminal, and navigate to the directory that contains the your <code>vw4</code> directory (assuming the name of your <code>virtualenv</code> is <code>vw4</code>). Then, run the following command:</p>

```
source vw4/bin/activate
```

<p align="justify">
Either way, after you have activated the <code>virtualenv</code>, navigate to the directory where the file with the <code>run()</code> method is. Suppose such file is named <code>vw4_test.py</code>. Then, run the following command:</p>

```
python3 vw4_test.py
```

<p align="justify">
VacuumWorld runs by default with a GUI. You can find a detailed explanation of it <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/User-Interface">here</a>.</p>


<p align="justify">
<b>PRO TIP</b>: have you noticed the <code>#!/usr/bin/env python3</code> at the top of every code example? Try including it in your file that contains the <code>run()</code> function, and then make it executable via terminal with (assuming a file named <code>vw4_test.py</code>)</p>

```
chmod 700 vw4_test.py
``` 
<p align="justify">That way you can run it as an executable via</p>

```
./vw4_test.py
```

### Notes regarding how to run VacuumWorld

<p align="justify">
<b>Important note A:</b> the <code>run()</code> method accept a number of named arguments. The optional ones are presented and discussed <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/Tips#additional-arguments-of-run">here</a>. On the other hand, four arguments are crucial: <code>default_mind</code>, <code>white_mind</code>, <code>green_mind</code>, and <code>orange_mind</code>. The first one (<code>default_mind</code>) must be included and assigned, except for a specific scenario detailed towards the end of the paragraph. The value assigned to <code>default_mind</code> represents the default mind that every agent will receive, unless a more specific mind overrides it for certain types of <code>VWActor</code>. Speaking of which, assigning a valid value different from <code>None</code> to <code>white_mind</code>, will override the default mind for each white <code>VWActor</code>. Likewise, the <code>green_mind</code> and <code>orange_mind</code> arguments (if valid, and not <code>None</code>) will override <code>default_mind</code> for all instances of green and orange <code>VWActor</code>. The <code>default_mind</code> argument can be omitted if and only if <code>white_mind</code>, <code>green_mind</code>, and <code>orange_mind</code> are all assigned. In every other scenario, not assigning <code>default_mind</code> will immediately trigger an error.</p>

<p align="justify">
<b>Important note B:</b> As mentioned earlier, each <code>VWCleaningAgent</code> of the same colour automatically shares the same surrogate. However, it is possible to assign different surrogates to different classes of <code>VWCleaningAgent</code>, where each class is identified by one colour. The following is an example of a program where each white <code>VWCleaningAgent</code> always performs a random action, each green <code>VWCleaningAgent</code> always broadcasts the same message, and each orange <code>VWCleaningAgent</code> always turns left. Also, each <code>VWCleaningAgent</code> stores the latest <code>VWObservation</code> and received <code>Iterable[BccMessage]</code>, overwriting any previously stored values. Note that <code>default_mind</code> can be left unassigned only because all the coloured minds are assigned.</p>

```python
#!/usr/bin/env python3

from typing import Iterable, Tuple, Union
from random import choice

from pystarworldsturbo.common.message import BccMessage

from vacuumworld import run
from vacuumworld.model.actor.mind.surrogate.vwactor_mind_surrogate import VWActorMindSurrogate
from vacuumworld.model.actions.vwmove_action import VWMoveAction
from vacuumworld.model.actions.vwturn_action import VWTurnAction
from vacuumworld.model.actions.vwidle_action import VWIdleAction
from vacuumworld.model.actions.vwbroadcast_action import VWBroadcastAction
from vacuumworld.model.actions.vwactions import VWAction
from vacuumworld.common.vwdirection import VWDirection
from vacuumworld.common.vwobservation import VWObservation


class WhiteMind(VWActorMindSurrogate):    
    def revise(self, observation: VWObservation, messages: Iterable[BccMessage]) -> None:
        self.__observation: VWObservation = observation
        self.__messages: Iterable[BccMessage] = messages

    def decide(self) -> Union[VWAction, Tuple[VWAction]]:
        return choice([VWMoveAction(), VWTurnAction(direction=VWDirection.left), VWTurnAction(direction=VWDirection.right)])


class GreenMind(VWActorMindSurrogate):
    def revise(self, observation: VWObservation, messages: Iterable[BccMessage]) -> None:
        self.__observation: VWObservation = observation
        self.__messages: Iterable[BccMessage] = messages

    def decide(self) -> Union[VWAction, Tuple[VWAction]]:
        if self.__observation.get_observer_id() is not None:
            return VWBroadcastAction(message="I am a green agent.", sender_id=self.__observation.get_observer_id())
        else:
            return VWIdleAction()


class OrangeMind(VWActorMindSurrogate):
    def revise(self, observation: VWObservation, messages: Iterable[BccMessage]) -> None:
        self.__observation: VWObservation = observation
        self.__messages: Iterable[BccMessage] = messages

    def decide(self) -> Union[VWAction, Tuple[VWAction]]:
        return VWTurnAction(direction=VWDirection.left)


if __name__ == "__main__":
    run(green_mind=GreenMind(), orange_mind=OrangeMind(), white_mind=WhiteMind())

```

<p align="justify">
The following is an example of a program where each white and green <code>VWCleaningAgent</code> always turn right, and each orange <code>VWCleaningAgent</code> always turns left. Also, each <code>VWCleaningAgent</code> stores the latest <code>VWObservation</code> and received <code>BccMessages</code>, overwriting any previously stored values. Note that the behaviour of each white and green <code>VWCleaningAgent</code> descends from <code>default_mind</code>, while the behaviour of each orange <code>VWCleaningAgent</code> derives from the fact that a different mind surrogate is assigned to <code>orange_mind</code>. Also, note that <code>default_mind</code> cannot be left unassigned, because not all the coloured minds are assigned.</p>

```python
#!/usr/bin/env python3

from typing import Iterable, Tuple, Union

from pystarworldsturbo.common.message import BccMessage

from vacuumworld import run
from vacuumworld.model.actor.mind.surrogate.vwactor_mind_surrogate import VWActorMindSurrogate
from vacuumworld.model.actions.vwturn_action import VWTurnAction
from vacuumworld.model.actions.vwactions import VWAction
from vacuumworld.common.vwdirection import VWDirection
from vacuumworld.common.vwobservation import VWObservation


class DefaultMind(VWActorMindSurrogate):
    def revise(self, observation: VWObservation, messages: Iterable[BccMessage]) -> None:
        self.__observation: VWObservation = observation
        self.__messages: Iterable[BccMessage] = messages

    def decide(self) -> Union[VWAction, Tuple[VWAction]]:
        return VWTurnAction(direction=VWDirection.right)


class OrangeMind(VWActorMindSurrogate):
    def revise(self, observation: VWObservation, messages: Iterable[BccMessage]) -> None:
        self.__observation: VWObservation = observation
        self.__messages: Iterable[BccMessage] = messages

    def decide(self) -> Union[VWAction, Tuple[VWAction]]:
        return VWTurnAction(direction=VWDirection.left)


if __name__ == "__main__":
    # `default_mind` cannot be left unassigned, because not all the coloured minds are assigned.
    run(default_mind=DefaultMind(), orange_mind=OrangeMind())

```

<p align="justify">In all the above examples the <code>decide()</code> method always outputs the same <code>VWAction</code> no matter what. In general, the <code>decide()</code> method is meant to output a different <code>VWAction</code>, depending on some conditions on the beliefs of the <code>VWCleaningAgent</code>. The Teleoreactive paradigm described <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/Teleoreactive-Programming">here</a> constitutes a good approach of how to do that.</p>

<p align="justify">
<b>Important note C:</b> the types defined in <code>pystarworldsturbo</code>, and <code>vacuumworld</code> need to be imported first, in order to be available while coding. A list of the most useful import statements for some of the types defined in <code>pystarworldsturbo</code>, and <code>vacuumworld</code> is available <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/Useful-VacuumWorld-Imports">here</a>.</p>

<p align="justify">
<b>Important note D:</b> You might have noticed that some of the code examples use class inheritance. <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/Tips#using-subclasses-to-better-organise-the-agent-minds">This page</a> explains how a sub-class can access attributes and methods defined by an ancestor class.</p>