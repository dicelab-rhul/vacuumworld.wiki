# Python

If you are a Python 3 guru skip this section, otherwise we have provided some useful tips based on previous questions from students.

## Type hints

<p align="justify">
Python is not a strictly typed language. While that allows for some flexibility, it can make difficult to track the type of a certain variable without running the program. Type hints are a system to keep track of the type of variables, class attributes, method parameters and return types, etc. Together with a good IDE and a static code analyser, type hints can be used to discover bugs before the program is run at all.</p>

For an introduction on type hints, read [the official doc](https://docs.python.org/3/library/typing.html). We strongly recommend you **always** use type hints whenever possible in your code.

## Live debugging with IPython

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

<p align="justify">
In the example above, <code>embed()</code> causes the execution to pause, and an interactive python shell to appear. From that shell, it is possible to enter python commands in the context of the current execution. One can read the value of certain variables, or even set new or existing variables for debugging purposes.</p>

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

<p align="justify">
To resume the execution, one just needs to input the <code>exit</code> command in the IPython shell. Another possible use case is to place <code>embed()</code> in a specific branch of an <code>if</code> statement, to check whether the correspondent code is reached. It is possible to place <code>embed()</code> in multiple places of the code for more debugging.</p>