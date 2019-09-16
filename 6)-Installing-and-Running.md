# Install and Run *VacuumWorld*

## Install

*VacuumWorld* requires Python *3.7+* and a single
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
    are using Python *3.7+*. **Note:** you don't have to use conda to do
    this.

3.  *VacuumWorld* is installed using the pip command:

    -   *pip install vacuumworld*

    This command will also install *pystarworlds*.

Run
---

To run *VacuumWorld* we must first create file that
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
using `python mymind.py` will start
*VacuumWorld*. You will be presented with an interface
which is described in detail in the next section. **Note:** minds for
the different coloured agents can be given as: `run(white_mind,
green_mind, orange_mind)`.
