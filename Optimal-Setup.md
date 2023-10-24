# Optimal Setup

<p align="justify">When programming agent behaviours in VacuumWorld, the recommended setup is as follows.</p>

## Use Visual Studio Code as your IDE

<p align="justify"><code>Visual Studio Code</code> (VSCode from now on) is the recommender IDE. You can download it from <a href="https://code.visualstudio.com/download">here</a>.</p>

## Optimal VSCode extensions

<p align="justify">We recommend the following VSCode extensions:</p>

* `Python` for a comprehensive Python support and syntax checking.
* `Sonarlint` for static code analysis.

<p align="justify">You can install both of them in VSCode from the <code>Extensions</code> menu entry in the vertical bar on the left.</p>

## Strict Syntax Checking and Import Auto Completion

<p align="justify">In your project main directory create (if it does not already exist) a new directory, and name it <code>.vscode</code>. Inside that directory, create (if it does not already exist) a new file, and name it <code>settings.json</code>. Finally, add the following lines to that file:</p>

```json
{
    "python.analysis.typeCheckingMode": "strict",
    "python.analysis.autoImportCompletions": true
}
```

<p align="justify"><b>IMPORTANT</b>: if there is already content in <code>settings.json</code>, just add the two relevant lines to the already existing lines within curly brackets.</p>