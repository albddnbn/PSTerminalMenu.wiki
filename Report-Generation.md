CSV and XLSX reports are generated at the end of many PSTerminalMenu core functions.

The **ImportExcel** Powershell module is used to generate XLSX files, CSV files should export without any additional modules.

## Filename / path creation

Most functions will attempt to use the [Get-OutputFileString](https://github.com/albddnbn/PSTerminalMenu/blob/main/utils/Get-OutputFileString.ps1) utility function to generate an output path, and default to using a standard name having to do with the function.

If the output filepath already exists, functions append a number to the end of the name.

## OutputFile variable

Report-generating functions should have an **$OutputFile** parameter.

$Outputfile values:

<table>
<tr>
<td>
'' (blank)
</td>
<td>
Function will create a default filename.
</td>
</tr>
<tr>
<td>
'n'
</td>
<td>
Function will output report to GridView.
</td>
</tr>
<tr>
<td>
Anything else
</td>
<td>
Function will try to use input string for filename creation.
</td>
</tr>
</table>

> [!IMPORTANT]
> CSV and XLSX reports are output to the _reports_ directory by default, in a subfolder corresponding to today's date.
