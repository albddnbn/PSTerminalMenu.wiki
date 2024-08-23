# File Operations

Several PSTerminalmenu functions perform various file operations and conversions.

## Convert-ImgtoBitmap

Converts given image file to .bmp / bitmap.

## Convert-PNGtoICO

Converts given PNG image to .ico / icon file.

## Copy-RemoteFiles

Collect specified file from group of remote computers, copy to folder on local system.

**This function is particularly useful if you need to collect log files**.

**Examples**:
1. Collect PrinterLogic logs from clients for room of computers having trouble connecting to the PrinterLogic cloud instance.
2. Collect logs output on clients from flashing BIOS through BIOS update executable.

## Send-Files

Sends specified file/folder to specified location on remote system(s).

**This function can be useful if you've just created a desktop shortcut for end-users and need to send it to a large number of computers at once**.

# Helpdesk Canned Responses

PSTerminalMenu offers a mechanism for creating "canned responses" that adhere to an organization's guidelines and standard operating procedures, that can be used in a support ticketing system for responses to end-users.

## Copy-CannedResponse

This function targets the **canned_responses** directory of PSTerminalMenu and presents a menu to the user of all canned response options.

Once a canned response is selected, the function will check for any variables contained within the response, and prompt the user for their values.

After substituting the supplied values for variables in the canned response, it is copied to the user's clipboard for use in a support ticketing system or email response to an end-user.

## Copy-SnippetToClipboard

This function targets the **snippets** directory of PSTerminalMenu and **is strictly for static content**. Snippets do not contain the variable functionality that canned responses do.

A menu is presented to the user of all files contained in the **snippets** directory. The selected file's content is copied to clipboard.

## New-CannedResponse

Creates a new canned response file, added to the **canned_responses** directory. Allows the user to add in variables of their choice, for example: the end-user's first or last name.

# Info-Gathering Functions

A number of functions that have been included in the PSTerminalMenu since it's creation are **information gathering** or **report-generating** functions, which target groups of remote computers and generate CSV/XLSX reports containing details including applications installed, users logged in, bios version/pc details, and more.

## Get-AssetInformation

## Get-ComputerDetails

## Get-ConnectedPrinters

## Get-CurrentUser

## Get-InstalledDotNetVersions

## Get-InventoryDetails

## Ping-TestReport

## Scan-ForApporFilePath

## Scan-SoftwareInventory

## Test-ConnectivityQuick

# Installations

A number of functions in PSTerminalMenu perform application installations, updates, or removals.

## Install-Application

## Install-NewTeams

## Install-SMARTNotebookSoftware

## Install-VeyonRoom

## Remove-TeamsClassic

# Network

Several functions in PSTerminal menu perform network-related tests.

## Ping-TestReport

## Test-ConnectivityQuick

## List-Connections (testing)

This function is currently in the testing phase - the idea behind it is to provide a mechanism that will catch outgoing TCP/UDP traffic to provide helpful information. For example, situations where an application is attempting to reach a licensing server, but port is not provided in documentation.

# Printers

A few functions in PSTerminal menu have to do with printers or connecting users/computers to printers.

## Add-PrinterLogicPrinter

This function is specific to PrinterLogic (a cloud-based print management solution that helps organizations move away from on-premises print servers). It uses executable(s) provided by the PrinterLogic client software to connect a client computer to a printer, through the organization's PrinterLogic cloud instance.

## Build-PrinterConnectionExe

This functions creates a Powershell script that connects a user to a specified printer, either on a print server or in an organization's PrinterLogic cloud instance.

It compiles the Powershell script into an executable that can be provided to an end-user for current and future use.

## Get-ConnectedPrinters

Generates a CSV/XLSX report (or outputs to Gridview) of any users logged into a computer along with which printers they have access to.

# Windows Users

A number of functions in PSTerminalMenu deal with maintenance, troubleshooting, or information gathering related to Windows Users and profiles of different sorts on a Windows system.

## Clear-CorruptProfiles

## Clear-FirefoxProfile

Occasionally, end-users will receive a message from Firefox stating that their profile 'cannot be loaded'. This function implements a common resolution having to do with removing the profiles.ini file, which is described in detail here: [https://support.mozilla.org/en-US/kb/how-run-firefox-when-profile-missing-inaccessible](https://support.mozilla.org/en-US/kb/how-run-firefox-when-profile-missing-inaccessible).

## Count-TempProfiles

## Get-CurrentUser

Generates CSV/XLSX report or outputs to GridView.
Current user logged in to system as well as whether they have the Zoom or Microsoft Teams applications running on their system.

## New-DriveMappingExe

## Set-ChromeClearDataOnExit
