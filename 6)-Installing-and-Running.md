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

###### If you already have `virtualenvwrapper` installed:

Open a terminal.
```
mkvirtualenv vw
workon vw
```
The virtual environment `vw` will be created in the default location (you probably know where, if you have `virtualenvwrapper` installed.
Any active virtual environment can be deactivated with `deactivate`.

###### If you do not have `virtualenvwrapper` installed:

Open a terminal, and navigate to the directory where you want the virtual environment to be located.
```
python3 -m pip install virtualenv
python3 -m venv vw
source vw/bin/activate
```
NOTE: if you get permission issues try: `python -m pip install virtualenv --user`.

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

class MyMind:

    def decide(self):
        pass #return actions
        
    def revise(self, observation, messages):
        pass #belief revision

vacuumworld.run(MyMind())
```

Run this file in your chosen IDE or from the command line with `python mymind.py`. You will be presented with an interface
which is described in detail in the next section. 

**Note:** minds for the different coloured agents can be given as: `vacuumworld.run(white_mind, green_mind, orange_mind)`, there are also some useful additional arguments which are discussed in further in later sections.

The following is an example of a program where every agent (irrespective of their colour) always performs a random action after storing their most recent perceptions.
```python
import random
import vacuumworld
from vacuumworld.vwc import action, direction

class MyMind:

    def decide(self):
        return [action.move(), action.turn(direction.left), action.turn(direction.right)][random.randint(0,2)]
        
    def revise(self, observation, messages):
        self.observation = observation
        self.messages = messages

vacuumworld.run(MyMind())
```
