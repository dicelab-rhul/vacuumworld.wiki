# Optimal Setup

<p align="justify">When programming agent behaviours in VacuumWorld, the recommended setup is as follows.</p>

## Use Visual Studio Code as your IDE

<p align="justify"><code>Visual Studio Code</code> (VSCode from now on) is the recommender IDE. You can download it from <a href="https://code.visualstudio.com/download">here</a>.</p>

## Optimal VSCode extensions

<p align="justify">We recommend the following VSCode extensions:</p>

* `Python` for a comprehensive Python support and syntax checking.
* `Sonarlint` for static code analysis.

<p align="justify">You can install both of them in VSCode from the <code>Extensions</code> menu entry in the vertical bar on the left.</p>

## Strict Syntax Checking and Auto Import Completion

<p align="justify">In your project main directory create (if it does not already exist) a new directory, and name it <code>.vscode</code>. Inside that directory, create (if it does not already exist) a new file, and name it <code>settings.json</code>. Finally, add the following lines to that file:</p>

```json
{
    "python.analysis.typeCheckingMode": "strict",
    "python.analysis.autoImportCompletions": true
}
```

<p align="justify"><b>IMPORTANT</b>: if there is already content in <code>settings.json</code>, just add the two relevant lines to the already existing lines within curly brackets.</p>

### Default Interpreter Path

<p align="justify">In order to maximise the utility of strict syntax checking, you can add a line forcing a default Python interpreter for your project to <code>settings.json</code>. Assuming your virtualenvs directory is <code>&lt;path-to-virtualenvs-dir&gt;</code>, and your virtual environment is named <code>vw4</code>, then edit <code>settings.json</code> like this:</p>

```json
{
    "python.defaultInterpreterPath": "<path-to-virtualenvs-dir>/vw4/bin/python",
    "python.analysis.typeCheckingMode": "strict",
    "python.analysis.autoImportCompletions": true
}
```

<p align="justify"><b>IMPORTANT</b>: please remember to replace <code>&lt;path-to-virtualenvs-dir&gt;</code> with the actual path of your virtualenvs directory.</p>

### Advantages

<p align="justify">When coupled with <a href="https://peps.python.org/pep-0483/">Type Hints</a>, Strict syntax checking and Sonarlint will warn you of most of the real and potential errors in your code, including, but not limited to:</p>

* Referencing non-existent (or not yet imported) symbols.
* Accessing non-existent attributes of objects.
* Accessing attributes from potentially `None` objects.
* Type mismatch in method arguments and variable assignings.
* Missing or non-compliant return statements.
* Variables shadowing builtin symbols.
* Too high <a href="https://www.sonarsource.com/docs/CognitiveComplexity.pdf">Cognitive Complexity</a> of methods.
 
