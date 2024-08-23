PSTerminalMenu offers a mechanism for creating "canned responses" that adhere to an organization's guidelines and standard operating procedures, that can be used in a support ticketing system for responses to end-users.

# Copy-CannedResponse

This function targets the **canned_responses** directory of PSTerminalMenu and presents a menu to the user of all canned response options.

Once a canned response is selected, the function will check for any variables contained within the response, and prompt the user for their values.

After substituting the supplied values for variables in the canned response, it is copied to the user's clipboard for use in a support ticketing system or email response to an end-user.

# Copy-SnippetToClipboard

This function targets the **snippets** directory of PSTerminalMenu and **is strictly for static content**. Snippets do not contain the variable functionality that canned responses do.

A menu is presented to the user of all files contained in the **snippets** directory. The selected file's content is copied to clipboard.

# New-CannedResponse

Creates a new canned response file, added to the **canned_responses** directory. Allows the user to add in variables of their choice, for example: the end-user's first or last name.