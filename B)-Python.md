# Python

If you are a Python 3 guru skip this section, otherwise we have provided some useful tips based on previous questions from students.

The `*` operator
---------------

Looking at the signature of the speak action: `action.speak(message, *recipients)` we spot the `*` operator.
`*` means we can supply 0 or more arguments to our function. This can be done in one of two ways:

-   `action.speak('hello', name_1, name_2)`

-   `action.speak('hello', *[name_1, name_2])`

**Remember:** passing no recipients will broadcast the message to all agents! e.g. `action.speak('hello')`

**IMPORTANT:** If you are unfamiliar with Python 3 - learn it! It is important for this course and you wont be able to complete the coursework without at least a basic understanding!

Live debugging with IPython
---------------
For debugging purposes, it is sometimes convenient to be able to access the entire state of the program (e.g., to check the value of the local variables) at specific points of the code. It is possible to do so thanks to `IPython`.

```python
from IPython import embed

def some_function():
    s = "bar"

    print("Give me the magic word")
    
    i = input() # Input from command line

    embed()

    if i == "kotr":
        s = "foo" + s
    else:
        s += "foo"

    return s
```

In the example above, `embed()` causes the execution to pause, and an interactive python shell to appear. From that shell, it is possible to enter python commands in the context of the current execution. One can read the value of certain variables, or even set new or existing variables for debugging purposes.

```console
test@test~$ python3 test.py
Give me the magic word
whatever
Python 3.8.6 (default, Sep 25 2020, 09:36:53) 
Type 'copyright', 'credits' or 'license' for more information
IPython 7.18.1 -- An enhanced Interactive Python. Type '?' for help.

In [1]: s
Out[1]: 'bar'

In [2]: i
Out[2]: 'whatever'

In [3]:

```

To resume the execution, one just needs to input the `exit` command in the IPython shell. Another possible use case is to place `embed()` in a specific branch of an `if` statement, to check whether the correspondent code is reached. It is possible to place `embed()` in multiple places of the code for more debugging.