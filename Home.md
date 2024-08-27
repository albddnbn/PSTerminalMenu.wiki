![PSTerminalMenu Banner](https://github.com/albddnbn/PSTerminalMenu/blob/d828d0994dcbace681fcb20b8dc10e6a6f8e8bad/docs/img/PSTerminalMenu_banner.png)

Welcome to the PSTerminalMenu Wiki! This wiki serves as the comprehensive guide for understanding, using, and contributing to the PSTerminalMenu project. Whether you're a new user or an experienced developer, you'll find all the information you need to get the most out of this tool.

## What is PSTerminalMenu?

PSTerminalMenu is a versatile PowerShell tool designed to streamline and simplify various administrative tasks. It provides an interactive terminal menu that allows users to select and execute a wide range of functions. The tool is centered around the `menu.ps1` script, which dynamically loads and executes functions while prompting the user for any existing parameter values.

## Key Features

<table>
  <tr>
    <td><strong>Interactive Menu</strong></td>
    <td>Easily navigate through categories and functions using an intuitive terminal menu.</td>
  </tr>
  <tr>
    <td><strong>Modular Design</strong></td>
    <td>Functions are organized into categories such as files, installs & updates, intune, network, policies, printers, scans, users, and utilities.</td>
  </tr>
  <tr>
    <td><strong>Extensible</strong></td>
    <td>Easily add new functions and categories by editing the <code>config.json</code> file.</td>
  </tr>
</table>

## Getting Started

To get started with PSTerminalMenu, follow these steps:

1. **Download the Repository**: Clone the repository or download the latest release.  

```powershell
git clone https://github.com/albddnbn/PSTerminalMenu.git
```

2. **Execute the Script**: Run the `menu.ps1` script with PowerShell.  

```powershell
## Execute the PSTerminalMenu main script
Powershell.exe -ExecutionPolicy Bypass ./Menu.ps1
```