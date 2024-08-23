A few functions in PSTerminal menu have to do with printers or connecting users/computers to printers.

# Add-PrinterLogicPrinter

This function is specific to PrinterLogic (a cloud-based print management solution that helps organizations move away from on-premises print servers). It uses executable(s) provided by the PrinterLogic client software to connect a client computer to a printer, through the organization's PrinterLogic cloud instance.

# Build-PrinterConnectionExe

This functions creates a Powershell script that connects a user to a specified printer, either on a print server or in an organization's PrinterLogic cloud instance.

It compiles the Powershell script into an executable that can be provided to an end-user for current and future use.

# Get-ConnectedPrinters

Generates a CSV/XLSX report (or outputs to Gridview) of any users logged into a computer along with which printers they have access to.