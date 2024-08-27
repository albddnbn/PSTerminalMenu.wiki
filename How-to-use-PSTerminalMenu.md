# How it works

At it's core, PSTerminalMenu is a series of **two menus**.

#### First Menu = **Category Selection**

Each category contains any number of functions, **all functions are located in the functions directory** and dot-sourced at the beginning of menu.ps1 execution.

#### Second Menu = **Function Selection**

Functions from the selected category are displayed, the chosen function is executed.

If the selected function has any parameters, the user will be prompted to enter values.


# Configuration through SupportFiles/config.json

[SupportFiles/config.json file](https://github.com/albddnbn/PSTerminalMenu/blob/b89012b67762c66239c184bb2bcac7a8968c8746/supportfiles/config.json)

> [!IMPORTANT]
> **Categories** and **functions** displayed by PSTerminalMenu can be easily modified through the *SupportFiles/config.json* configuration file.

## Adding a category

Example of adding a new category, named: **"Registry Edits"**

![Adding "Registry Edits" category](https://github.com/albddnbn/PSTerminalMenu/blob/7a5a399768c2c01c7108f5e451b3927c0a986f1d/docs/img/adding_category.png)

Complete text added to categories object: ```"registry_edits": [],```

## Adding a function

Example of adding a new function to the _Files_ category called: **Create-SampleFile**

![Adding Create-SampleFile function to Files category.](https://github.com/albddnbn/PSTerminalMenu/blob/b89012b67762c66239c184bb2bcac7a8968c8746/docs/img/adding_function.png)