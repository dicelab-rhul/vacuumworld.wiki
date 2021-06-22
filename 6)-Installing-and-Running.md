# Install and Run Vacuum World

## Install

Vacuum World requires Python 3.7+ (3.8.x works as well) and two dependencies, `pillow` and `pystarworlds`. `pystarworlds` is
a python based MAS develop platform developed here at RHUL by members of
DiceLab, for details you can look at the [github
repository](https://github.com/dicelab-rhul/pystarworlds/), its
development is on going.
 
-------------------------

### Step 1 (Recommended): Create a Python virtual environment

#### Option 1: virtualenv 

Requires Python 3.7+ to be installed, and some (very basic) familiarity with the command line interface.

##### Windows

Open a terminal (either Powershell, or cmd.exe), and navigate to the directory where you want the virtual environment to be located.

```
python3 -m pip install virtualenv
python3 -m venv vw
./vw/Scripts/activate
```

##### Linux / MacOS

###### If you have `virtualenvwrapper` installed:

Open a terminal.

```
mkvirtualenv vw
workon vw
```

###### If you do not have `virtualenvwrapper` installed:

Open a terminal, and navigate to the directory where you want the virtual environment to be located.

```
python3 -m pip install virtualenv
python3 -m venv vw
source vw/bin/activate
```
NOTE: if you get permission issues try: `python3 -m pip install virtualenv --user`.

Any active virtual environment can be deactivated with `deactivate`.

#### Option 2: Anaconda

Install [Anaconda](https://docs.anaconda.com/anaconda/install/).
```
conda create -n vw python=3.7
conda activate vw
```

Any active virtual environment can be deactivated with `deactivate`.

---

### Step 2: Install

```
pip install vacuumworld 
```

This command will also install the required dependencies.

---

## Run


To run Vacuum World we must first create a Python file that contains the agent mind we want to use. The general structure of the
file is outlined below:

```python
import vacuumworld
from vacuumworld.vwc import action, direction

class MyMind():
    def decide(self):
        pass #return actions
        
    def revise(self, observation, messages):
        pass #belief revision

vacuumworld.run(default_mind=MyMind())
```

Run this file in your chosen IDE or from the command line with `python mymind.py`. You will be presented with an interface
which is described in detail in [[the next section|7)-Interface]]. 

**Important note:** many arguments can be passed to `vacuumworld.run()`. The less important ones will be discussed in [[a later section|A)-Tips]] . On the other hand, four arguments are crucial: `default_mind`, `white_mind`, `green_mind`, and `orange_mind`. The first one (`default_mind`) has not a default value, and must always be passed, except for a specific condition highlighted below. The value assigned to `default_mind` represents the default mind that every agent will receive, unless a more specific mind overrides it for certain types of agents. Speaking of which, passing a non-NoneType value to `white_mind`, will override the default mind for white agents. A similar consideration can be made for the `green_mind` and `orange_mind` arguments. The only case when `default_mind` can be left unassigned is when `white_mind`, `green_mind`, and `orange_mind` are all assigned. In any other case, not assigning `default_mind` will trigger an error.

The following is an example of a program where white agents always perform a random action, green agents always broadcast the same message, and orange agents always turn left. Also, each agent stores the latest observation and received messages, overwriting any previously stored values. Note that `default_mind` can be left unassigned only because all the coloured minds are assigned.

```python
import random
import vacuumworld
from vacuumworld.vwc import action, direction

class WhiteMind():
    def decide(self):
        return [action.move(), action.turn(direction.left), action.turn(direction.right)][random.randint(0,2)]
        
    def revise(self, observation, messages):
        self.observation = observation
        self.messages = messages

class GreenMind():
    def decide(self):
        return action.speak("I am a green agent.")

    def revise(self, observation, messages):
        self.observation = observation
        self.messages = messages

class OrangeMind():
    def decide(self):
        return action.turn(direction.left)

    def revise(self, observation, messages):
        self.observation = observation
        self.messages = messages

# default_mind can be left unassigned only because all the coloured minds are assigned.
vacuumworld.run(white_mind=WhiteMind(), green_mind=GreenMind(), orange_mind=OrangeMind())
```

The following is an example of a program where white and green agents always turn right, and orange agents always turn left. Also, each agent stores the latest observation and received messages, overwriting any previously stored values. Note that the behaviour of white and green agents descends from `default_mind`, while the behaviour of orange agents derives from the fact that a different mind is assigned to `orange_mind`. Also, note that `default_mind` cannot be left unassigned, because not all the coloured minds are assigned.

```python
import random
import vacuumworld
from vacuumworld.vwc import action, direction

class DefaultMind():
    def decide(self):
        return action.turn(direction.right)

    def revise(self, observation, messages):
        self.observation = observation
        self.messages = messages

class OrangeMind():
    def decide(self):
        return action.turn(direction.left)

    def revise(self, observation, messages):
        self.observation = observation
        self.messages = messages

# default_mind cannot be left unassigned, because not all the coloured minds are assigned.
vacuumworld.run(default_mind=DefaultMind(), orange_mind=OrangeMind())
```
