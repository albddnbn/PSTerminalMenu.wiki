# How it works

At it's core, PSTerminalMenu is a series of **two menus**.

The first menu is **category selection**.

Each category contains any number of functions, **all functions are located in the functions directory** and dot-sourced at the beginning of menu.ps1 execution.

The second menu is **function selection**.

Functions from the selected category are displayed, the chosen function is executed.

If the selected function has any parameters, the user will be prompted to enter values.


# Configuration through SupportFiles/config.json

> [!IMPORTANT]
> **Categories** and **functions** displayed by PSTerminalMenu can be easily modified through the *SupportFiles/config.json* configuration file.