# Install and Run Vacuum World

## Install

Vacuum World requires Python 3.7+ and two dependencies, `pillow` and `pystarworlds`. `pystarworlds` is
a python based MAS develop platform developed here at RHUL by members of
DiceLab, for details you can look at the [github
repository](https://github.com/dicelab-rhul/pystarworlds/), its
development is on going.
 
-------------------------

### Step 1 (Recommended): Create a Python virtual environment

#### Option 1: virtualenv 

Requires Python 3.7+ to be installed.

First navigate to a directory where you want the virtual environment to be located.

##### Windows

```
python3 -m pip install virtualenv
python3 -m venv vw
./vw/Scripts/activate
```

##### Linux / MacOS

```
python3 -m pip install virtualenv
python3 -m venv vw
source vw/bin/activate
```
NOTE: if you get permission issues try: `python -m pip install virtualenv --user`.

The virtual environment can be deactivated with `deactivate`.

#### Option 2: Anaconda

Install [Anaconda](https://docs.anaconda.com/anaconda/install/).
```
conda create -n vw python=3.7
conda activate vw
```

The virtual environment can be deactivated with `deactivate`.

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
