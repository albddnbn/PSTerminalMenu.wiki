# File Operations

Several PSTerminalmenu functions perform various file operations and conversions.

## Convert-ImgtoBitmap

Converts given image file to .bmp / bitmap.

Uses the **Get-Image** and **Convert-ImgtoBitmap** functions from: [https://github.com/dwj7738/PowershellModules/blob/master/PSImageTools/](https://github.com/dwj7738/PowershellModules/blob/master/PSImageTools/)

## Convert-PNGtoICO

Converts given PNG image to .ico / icon file.

**Sourced from**: [https://www.powershellgallery.com/packages/RoughDraft/0.1/Content/ConvertTo-Icon.ps1](https://www.powershellgallery.com/packages/RoughDraft/0.1/Content/ConvertTo-Icon.ps1) and 'wrapped' for PSTerminalMenu.

## Copy-RemoteFiles

Collect specified file from group of remote computers, copy to folder on local system.

> [!TIP]
> Useful for collecting log files from groups of machines.

**Examples**:
1. Collect PrinterLogic logs from clients for room of computers having trouble connecting to the PrinterLogic cloud instance.
2. Collect logs output on clients from flashing BIOS through BIOS update executable.

## Send-Files

Sends specified file/folder to specified location on remote system(s).

> [!TIP]
> Useful for sending shortcuts, application executables, or other files to groups of computers efficiently.

***  


# Helpdesk Canned Responses

PSTerminalMenu offers a mechanism for creating "canned responses" that adhere to an organization's guidelines and standard operating procedures, that can be used in a support ticketing system for **quick, efficient, personalized responses** to end-users.

## Copy-CannedResponse

This function targets the **canned_responses** directory of PSTerminalMenu and presents a menu to the user of all canned response options.

Once a canned response is selected, the function will check for any variables contained within the response, and prompt the user for their values.

After substituting the supplied values for variables in the canned response, it is copied to the user's clipboard for use in a support ticketing system or email response to an end-user.

## Copy-SnippetToClipboard

This function targets the **snippets** directory of PSTerminalMenu and **is strictly for static content**. Snippets do not contain the variable functionality that canned responses do.

A menu is presented to the user of all files contained in the **snippets** directory. The selected file's content is copied to clipboard.

## New-CannedResponse

Creates a new canned response file, added to the **canned_responses** directory. Allows the user to add in variables of their choice, for example: the end-user's first or last name.

***  

# Info-Gathering Functions

A number of functions that have been included in the PSTerminalMenu since it's creation are **information gathering** or **report-generating** functions, which target groups of remote computers and generate CSV/XLSX reports containing details including applications installed, users logged in, bios version/pc details, and more.

All functions **will** create CSV files, and **will attempt** to create XLSX files using the **ImportExcel** Powershell module.

> [!NOTE]
> See the **Report Generation** section for more info on csv/xlsx creation: [https://github.com/albddnbn/PSTerminalMenu/wiki/Report-Generation](https://github.com/albddnbn/PSTerminalMenu/wiki/Report-Generation)

## Get-AssetInformation

Retrieves basic information from computers include:
* Computer make/model
* BIOS Version/Release Date
* Asset Tag value (collected through Dell CCTK or using win32_bios CIM class)
* Serial number
* Any available monitor info (models, serial numbers)

**Examples**:
1. Check asset tag assigned to computer through BIOS (verify it matches inventory records)
2. Check whether monitors are registered as connected to computers (also verify connected monitor info for inventory records)

## Get-ComputerDetails

Collects basic information from remote computers including:
1. Computer make/model
2. Windows Build
3. BIOS Version/Release Date
4. Total RAM available
5. System Uptime
6. Last Boot time
7. Current/active user logged in (via get-process explorer.exe -includeusername)

**Examples**:
1. Checking for occupied computers
2. Verifying scheduled reboots are working correctly on machines (**check system uptime / last boot time**)
3. **Generate CSV/XLSX report** containing Windows Build information to ensure computers are up to organization standard/requirements

## Get-ConnectedPrinters

Outputs csv/xlsx or gridview containing users logged in to target computers as well as a listing of their **connected printers**.

**Examples**:
1. Verify end-user(s) connection (or lack of connection) to a printer
2. Verify groups of computers are automatically 'mapping' printers correctly based on physical or logical network location

## Get-CurrentUser

**This function may seem the same as Get-ComputerDetails...** but it does have a useful twist.

Get-CurrentUser will show the current user logged in to the system(s), as well as whether the **Microsoft Teams** and **Zoom** (videoconferencing) applications are currently being used on the system.

**Examples**:
1. Check for occupied computers
2. Check Teams / Zoom process status - **this can be important when updating the Teams or Zoom applications on the fly in response to issues/complaints from end-user**. Some of the update scripts contained in PSTerminalMenu and elsewhere will force-close these applications before updating.

> [!TIP]
> Closing a running process could interrupt a meeting for the end-user.

## Get-InstalledDotNetVersions

Takes inventory of any Microsoft .NET installations on target system(s) using method found here:

[https://stackoverflow.com/questions/3487265/powershell-script-to-return-versions-of-net-framework-on-a-machine](https://stackoverflow.com/questions/3487265/powershell-script-to-return-versions-of-net-framework-on-a-machine)

**Examples**:
1. Verify existence (or nonexistence) of .NET Framework on computers requiring it as a dependency for software installation.

## Get-InventoryDetails

Creates report from inventory/asset related details of target system(s). Mostly tested with Dell systems.

Items collected include:
1. Computer/BIOS Asset Tag
2. Splits hostname at '-' and extracts the first element.

> [!NOTE]
> Depending on hostname 'scheme' of organization - might output relevant details like location.

3. Computer manufacturer/model
4. Computer serial number
5. Connected monitor info - models and serial numbers - **extracted monitor serial numbers can be a bit hit or miss**.

## Scan-ForApporFilePath

Scans target system(s) for **existence of a file or application** and outputs CSV/XLSX report showing whether the item is present or not present on computers.

**Examples**:
1. Quick software inventories to verify existence of single application.
2. Verify existence of log, configuration, executable, or shortcut files on target system(s).

## Scan-SoftwareInventory

Generate CSV/XLSX Software Inventory of target system(s).

A single CSV is created for **each target system**.

A single XLSX is created overall, with a **worksheet containing the software inventory of each target system**.

Extracts relevant details about each matching application:
1. Windows registry key path
2. Display Name
3. Uninstall String
4. Version
5. Publisher
6. Install Location
7. Product code (if exists)
8. Install date

### Targeted Software Inventory

> [!TIP]
> Get-SoftwareInventory also allows the option for a **Targeted Application Search**. You can provide a comma-separated list of strings when prompted for the ApplicationName parameter.

The function will separate the input by commas, then loop through the provided strings searching for any matching application DisplayNames on each target system.

## Test-ConnectivityQuick

Quickly test connectivity to group of target computer(s).

Outputs to terminal and GridView - no CSV/XLSX report for this one..

Used to quickly test whether groups of remote computers are responsive on the network.

***  

# Installations

A number of functions in PSTerminalMenu perform application installations, updates, or removals.

## Install-Application

Uses the **deploy/applications** directory of PSTerminalMenu to display an menu of available applications to the menu user.

The user is able to select **multiple applications** and specify target computer(s).

PSTerminalMenu copies the corresponding application(s) folders to target computer(s) C:\temp directories and runs installations using the command:

```powershell
Powershell.exe -ExecutionPolicy Bypass ./Deploy-[application name].ps1 -DeploymentType 'Install' -Deploymode 'silent'
```

**By default**, the script is build to handle Powershell App Deployment Toolkit deployment folders that follow the standard structure.

Example of standard structure (Zoom deployment): [https://silentinstallhq.com/zoom-desktop-client-install-and-uninstall-powershell/](https://silentinstallhq.com/zoom-desktop-client-install-and-uninstall-powershell/)

## Install-NewTeams

Uses function similar to: [https://www.itsbalto.com/en/posts/install-new-microsoft-teams-with-powershell/](https://www.itsbalto.com/en/posts/install-new-microsoft-teams-with-powershell/) to remove Microsoft Teams Classic and install/provision the New Microsoft Teams client software.

Manually removes some Microsoft Teams Classic info from Windows Registry.

## Install-SMARTNotebookSoftware

Depends on **deploy/irregular/SMARTNotebook** PSADT deployment folder in PSTerminalMenu to install SMART Learning Suite with or without SMART board drivers depending on argument values.

## Install-VeyonRoom

_Requires the Veyon PSADT deployment folder, stored in the **deploy/irregular** directory by default._

Allows user to specify **Veyon master computer**, remaining machines are Veyon clients - Veyon software installed on all machines.

> [!NOTE]  
> **Adding Veyon clients to Master**:  
> At the moment, I haven't been able to figure out a workaround for this - the script to **create Veyon Location** and **add Veyon clients to be viewable/controllable by Veyon Master over the network** has to be run while directly logged into the Veyon Master.

Install-VeyonRoom will output a script that can be run while logged in directly or via **RDP**. This script can be run on any computer that has a Veyon Master/Instructor installation to create the Location and add clients.

_I believe this is a security feature/limitation of Veyon software, but I am interested in any workarounds that are found or available._

## Remove-TeamsClassic

Removes the Microsoft Teams Classic application from target system(s) using: **localscripts\Purge-TeamsClassic.ps1**.

**Purge-TeamsClassic.ps1** uses information from this article: [https://lazyadmin.nl/powershell/microsoft-teams-uninstall-reinstall-and-cleanup-guide-scripts/](https://lazyadmin.nl/powershell/microsoft-teams-uninstall-reinstall-and-cleanup-guide-scripts/) to remove both system-wide and user installations of the application.

***  

# Intune

## Get-IntuneHardwareIDs

A wrapper for [https://github.com/okieselbach/Intune/blob/master/Get-WindowsAutoPilotInfo.ps1](https://github.com/okieselbach/Intune/blob/master/Get-WindowsAutoPilotInfo.ps1) to collect HWIDs for importing devices to Intune.

The point of the wrapper is to allow **usage of TargetComputer parameter**, which allows for submission of 'hostname substrings' to target groups of computers.


## New-IntuneWin32App

Uses **IntuneWinAppUtil.exe** from: [https://github.com/microsoft/Microsoft-Win32-Content-Prep-Tool/tree/master](https://github.com/microsoft/Microsoft-Win32-Content-Prep-Tool/tree/master) to generate an .intunewin package from a target folder and installation file.

***  

# Network

Several functions in PSTerminal menu perform network-related tests or functions. Note that network responsiveness can sometimes be a network issue, or an issue with something else like Power and Sleep settings in the OS and BIOS.

## Ping-TestReport

Pings target system(s) the **specified number of times** and generates a report with results including:
* Pings sent compared to responses received
* Percentage of packet loss for each target machine

**Examples**:
1. Pinpoint areas in the network that are non-responsive or experiencing network latency issues.
2. Ping tests can also help identify **issues with Power/sleep settings**, configured through the Operating System or BIOS settings.

_I had a situation at work where I was convinced it was a networking issue based on ping tests, until I realized that computers NIC cards were not allowing them to 'wake up' from sleep successfully when pinged._

## Stop-WifiAdapters

Stop and optionally disable active Wi-Fi adapters on target system(s).

Will only interact with Wi-Fi adapter if there is an active/registered Ethernet connection as well.

> [!TIP]
> **Active/connected Wi-Fi adapters** can cause issues for computers that are also hard-wired to the network.

## Test-ConnectivityQuick

Quickly test connectivity to group of target computer(s).

Outputs to terminal and GridView - no CSV/XLSX report for this one..

Used to quickly test whether groups of remote computers are responsive on the network.

> [!NOTE]
> _If I had a dollar for every boot-related error I've been able to pinpoint using this simple ping test over the course of ~2 years, I would be able to purchase something for myself worth several hundred dollars._

## List-Connections (testing)

This function is currently in the testing phase - the idea behind it is to provide a mechanism that will catch outgoing TCP/UDP traffic to provide helpful information. For example, situations where an application is attempting to reach a licensing server, but port is not provided in documentation.

***  

# Printers

A few functions in PSTerminal menu have to do with printers or connecting users/computers to printers.

## Add-PrinterLogicPrinter

This function is specific to PrinterLogic (a cloud-based print management solution that helps organizations move away from on-premises print servers). It uses executable(s) provided by the PrinterLogic client software to connect a client computer to a printer, through the organization's PrinterLogic cloud instance.

## Build-PrinterConnectionExe

This functions creates a Powershell script that connects a user to a specified printer, either on a print server or in an organization's PrinterLogic cloud instance.

It compiles the Powershell script into an executable that can be provided to an end-user for current and future use.

## Get-ConnectedPrinters

Outputs csv/xlsx or gridview containing users logged in to target computers as well as a listing of their **connected printers**.

**Examples**:
1. Verify end-user(s) connection (or lack of connection) to a printer
2. Verify groups of computers are automatically 'mapping' printers correctly based on physical or logical network location

***  

# Windows Users

A number of functions in PSTerminalMenu deal with maintenance, troubleshooting, or information gathering related to Windows Users and profiles of different sorts on a Windows system.

## Clear-CorruptProfiles

Cycles through target system(s) C:\Users directory searching for 'temporary' user folders, **which are a sign that the user's profile/files did not load correctly**. The function removes any corresponding profile for affected users in the Windows registry, and renames or deletes folders as necessary.

> [!IMPORTANT]
> The **$env:USERDOMAIN** variable is used to search for temporary folders - so this may have to be adjusted depended on your organization's temporary folder naming scheme.

This function can be instructed to skip over computers that are in active use.

**Examples**:
* Target large groups of computers to pre-emptively deal with profile/home directory issues before they're realized by the end-user.

## Clear-FirefoxProfile

Occasionally, end-users will receive a message from Firefox stating that their profile 'cannot be loaded'. This function implements a common resolution having to do with removing the profiles.ini file, which is described in detail here: [https://support.mozilla.org/en-US/kb/how-run-firefox-when-profile-missing-inaccessible](https://support.mozilla.org/en-US/kb/how-run-firefox-when-profile-missing-inaccessible).

## Count-TempProfiles

Counts temporary user folders on target system(s) and outputs report containing each affected computer and user, complete with how many temporary folders the user has on that particular system.

**Examples**:
* Get an idea of specific end-users who are having ongoing issues with their profiles and home directories loading correctly on machines upon login.

## New-DriveMappingExe

Creates Powershell script that **persistently** maps the specified network location / drive letter and uses the **PS2EXE** module to compile the script into an executable that can be provided to an end-user for current and future user.

## Set-ChromeClearDataOnExit

Sets policy on target system(s) to force Google Chrome to delete browsing data and history after each use.
