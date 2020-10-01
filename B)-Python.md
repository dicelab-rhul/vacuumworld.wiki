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
