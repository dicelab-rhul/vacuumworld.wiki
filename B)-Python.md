# Python

If you are a Python guru don't bother reading this section, otherwise we
have provided some useful Pythonic tips.

The `*` operator
---------------

Looking at the signature of the speak action: `action.speak(message, *recipients)` we spot the `*` operator.
`*` means we can supply 0 or more arguments to our function. This can be done in one of two ways:

-   `action.speak('hello', name_1, name_2)`

-   `action.speak('hello', *[name_1, name_2])`

**Remember:** passing no recipients will broadcast the message to all agents! `action.speak('hello')`
