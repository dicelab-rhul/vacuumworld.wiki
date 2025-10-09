# Troubleshooting

<p align="justify">
This page contains a number of useful checklists you can refer to when experiencing issues with VacuumWorld.</p>

## Why do I get &lt;some-error&gt; when installing VacuumWorld?

- <p align="justify">Are you trying to install VacuumWorld on an <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/Installing-and-Running#disclaimer">unsupported OS</a> (such as all versions of MacOS/Windows)?</p>

- <p align="justify">Did you create a <code>virtualenv</code>, as specified in the <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/Installing-and-Running#step-1-create-a-python-virtual-environment">installation guide</a>?</p>

- <p align="justify">Is your <code>python</code> version <code>&ge;3.13</code>?

- <p align="justify">Did you keep your <code>virtualenv</code> active throughout the <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/Installing-and-Running#step-2-install-vacuumworld">entire procedure</a>?</p>

- <p align="justify">Did you misspell any of the commands?</p>

- <p align="justify">Do you have any shell alias that might collide with one or more of the commands?</p>

## Why does VacuumWorld crash as soon as I run it?

- <p align="justify">Did you install VacuumWorld on an <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/Installing-and-Running#disclaimer">unsupported OS</a> (such as all versions of MacOS/Windows)?</p>

- <p align="justify">Did you create a <code>virtualenv</code>, as specified in the <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/Installing-and-Running#step-1-create-a-python-virtual-environment">installation guide</a>?</p>

- <p align="justify">Is your <code>python</code> version <code>&ge;3.13</code>?

- <p align="justify">Is your <code>virtualenv</code> active?</p>

- <p align="justify">Are you using the <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/Changelog">most recent</a> version of VacuumWorld?</p>

- <p align="justify">Did you misspell any of the commands?</p>

- <p align="justify">Are you correctly importing any non-built-in symbol that you use in your code?</p>

- <p align="justify">Do you have any shell alias that might collide with one or more of the commands?</p>

- <p align="justify">Is there any issue with your code (see <a href="#why-does-my-code-make-vacuumworld-crash">next</a> checklist)?</p>

## Why does my code make VacuumWorld crash?

- <p align="justify">Did you go through the <a href="#why-does-vacuumworld-crash-as-soon-as-i-run-it">previous</a> checklist?</p>

- <p align="justify">Did you remember to wrap <code>run()</code> with <code>if __name__ == "__main__":</code>, as per <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/Installing-and-Running#prerequisites">this guide</a>?</p>

- <p align="justify">Did you pass the surrogate mind(s) you coded to <code>run()</code> correctly? You might want to re-check <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/Installing-and-Running#notes-regarding-how-to-run-vacuumworld">this section</a>.</p>

- <p align="justify">If you passed additional arguments to <code>run()</code>, did you follow the rules specified <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/Tips#additional-arguments-of-run">here</a>?</p>

- <p align="justify">Did you unwrap the <code>PyOptional[VWLocation]</code> returned by an <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/Perceptions#observation-api">Observation API method</a>, and checked that it is not <code>empty</code> before calling any of the <code>VWLocation</code> <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/Perceptions#vwlocation-api">API methods</a>?</p>

- <p align="justify">More in general: are you checking that a <code>PyOptional</code> is not empty before unwrapping it, and calling any of the methods of the wrapped object?</p>

- <p align="justify">Are you checking (or asserting) that a return value (or a method parameter) is not <code>None</code> before calling any of its methods? (This does not apply to <code>PyOptional</code> - see above)</p>

- <p align="justify">Did you attempt to access anything <code>private</code> from a python object (anything starting with <code>__</code>)? Don't do that: use the <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/Perceptions#perception-type-1-observation">API methods</a> instead.</p>

- <p align="justify">Are you using something that is specific to <code>python2</code> (such as the <code>print</code> statement rather than <code>print()</code>)? Remember, VacuumWorld requires and assumes <code>python3.13+</code>.</p>

- <p align="justify">Did you try to load a corrupted file, or a file referring to an older version of VacuumWorld?</p>

## Why does VacuumWorld instantly close without any error as soon as I run it?

- <p align="justify">Did you remember to include the following lines of code (passing the appropriate <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/Installing-and-Running#notes-regarding-how-to-run-vacuumworld">mandatory</a> and <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/Tips#additional-arguments-of-run">optional</a> arguments to <code>run()</code>) in the file you are trying to run with <code>python3</code>?</p>

```python
# At the top of the file.
from vacuumworld import run

# ...

# At the bottom of the file.
if __name__ == "__main__":
    run(<arguments-here>)

```