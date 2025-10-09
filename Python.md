# Python
## Type hints

<p align="justify">
Python is not a strictly typed language. While that allows for some flexibility, it can make difficult to track the type of a certain variable without running the program. Type hints allow to keep track of the type of variables, attributes, method parameters, return types, etc. Together with a good IDE (e.g., <a href="https://code.visualstudio.com/">Visual Studio Code</a>) and a static code analyser (e.g., the one included in the Python extension for Visual Studio Code), type hints can be used to discover bugs before the program is run at all.</p>

<p align="justify">
For an introduction on type hints, read <a href="https://docs.python.org/3/library/typing.html">the official documentation</a>. We strongly recommend you <b>always</b> use type hints whenever possible in your code. You may have notice that this Wiki always uses type hints in every code example.</p>

## Live debugging with IPython

<p align="justify">
For debugging purposes, it is sometimes convenient to be able to access the entire state of the program (e.g., to check the value of the local variables) at specific points of the code. It is possible to do so thanks to <code>IPython</code>.</p>

```python
from IPython import embed


def some_function() -> str:
    s: str = "bar"

    print("Give me the magic word")

    i: str = input() # Input from command line

    embed()

    if i == "kotr":
        s = "foo" + s
    else:
        s += "foo"

    return s


if __name__ == "__main__":
    some_function()
```

<p align="justify">
In the example above, <code>embed()</code> causes the execution to pause, and an interactive python shell to appear. From that shell, it is possible to enter python commands in the context of the current execution. One can read the value of certain variables, or even set new or existing variables for debugging purposes.</p>

```console
test@test~$ python3 test.py
Give me the magic word
whatever
Python 3.13.7 (main, Aug 20 2025, 22:17:40) [GCC 14.3.0]
Type 'copyright', 'credits' or 'license' for more information
IPython 8.35.0 -- An enhanced Interactive Python. Type '?' for help.

In [1]: s
Out[1]: 'bar'

In [2]: i
Out[2]: 'whatever'

In [3]:


```

<p align="justify">
To resume the execution, one just needs to input the <code>exit</code> command in the IPython shell. Another possible use case is to place <code>embed()</code> in a specific branch of an <code>if</code> statement, to check whether the correspondent code is reached. It is possible to place <code>embed()</code> in multiple places of the code for more debugging.</p>