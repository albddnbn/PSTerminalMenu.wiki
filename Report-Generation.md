CSV and XLSX reports are generated at the end of many PSTerminalMenu core functions.

The **ImportExcel** Powershell module is used to generate XLSX files, CSV files should export without any additional modules.

## Filename / path creation

Most functions will attempt to use the [Get-OutputFileString](https://github.com/albddnbn/PSTerminalMenu/blob/main/utils/Get-OutputFileString.ps1) utility function to generate an output path, and default to using a standard name having to do with the function.

If the output filepath already exists, functions append a number to the end of the name.

> [!IMPORTANT]
> CSV and XLSX reports are output to the _reports_ directory by default, in a subfolder corresponding to today's date.
