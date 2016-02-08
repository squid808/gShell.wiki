#Invoke-ScopeManager

##Summary
Initiate an interactive gShell wizard that will help you choose which scopes you want to choose.

##Syntax
```powershell
Invoke-ScopeManager [[-ApiName] <string>] [[-ApiVersion] <string>]
    [[-PreSelectScopes] <ScopeSelectionTypes> {None | All | ReadOnly |
    ReadWrite}] [-WhatIf] [-Confirm]  [<CommonParameters>]
```

##Detailed Description
Invoke-ScopeManager will start an interactive wizard within the PowerShell prompt that allows you to choose which scopes you want to authenticate against for a given API. You can have gShell show you a list of scopes used by any available cmdlets, or you can choose your own if you already know.

The scopes are what Google uses for permissions so the more scopes you include, the more permissions you grant gShell to your account(s). Some scopes are redundant, for instance *users.readonly* would be included in *users*.

The scopes set with the wizard are unique for each API for each account, and need to be set up for each. The scopes set up for an account can be reset later using this Cmdlet, if necessary.

See the example to get an idea.

After the script runs, your default web browser will open with a request to allow the API to use your Google account with the permissions (scopes) you have indicated.  So before you run the command, make sure you are logged out of Google Apps.  Then, when presented with a request for credentials, enter in an account that you generally use for service accounts.

Note that the account that you use must have Google API access enabled on it.

Note: In the oauth2:v2 API, the third scope shown below is *always* required. As such, it is not given a number. This is used to help determine that the domain provided matches the domain of the authenticated user, and adjust if necessary.
- https://www.googleapis.com/auth/userinfo.email (Required for gShell) - View
your email address)

Note:  In option 2, admin:directory_v1, a number of the scopes are not mutually compatible.  If you would like to conduct basic user management, as a suggestion, use:  8,10,11,14,15,19,20,23


##Parameters
#####*ApiName*
If you would like to skip the interactive wizard and pre-choose your scopes, this is the name of the API for which you are choosing scopes.

#####*ApiVersion*
If you would like to skip the interactive wizard and pre-choose your scopes, this is the version of the API for which you are choosing scopes.

#####*PreSelectScopes*
If you would like to skip the interactive wizard and pre-choose your scopes, this is the type of the scopes you are choosing. Values are: None, All or ReadOnly.

#####*UserName - DEPRECIATED IN 0.0.8.0*
A username you'd like to authenticate. It's not necessary, since the authentication will make you choose an account anyways. It just helps gShell if you want to update an existing user.

##Examples

####-------------------------- EXAMPLE 1 --------------------------
Command Prompt: *C:\PS>*
```powershell
> Invoke-ScopeManager -ApiName admin -ApiVersion reports_v1 -PreSelectScopes ReadOnly
```

#####Description
In this example, the user has set it up so that the user they authenticate against will only have read-only permissions for the Reports API. They explicitly provided the API name, version and scope types.


####-------------------------- EXAMPLE 2 --------------------------
Note: In powershell, text is colored for easy viewing.

Command Prompt: *C:\PS>*
```powershell
> Invoke-ScopeManager
Please choose an API to explore its scope options:

[1]	oauth2:v2
[2]	admin:directory_v1
[3]	admin:reports_v1

Enter the number of your choice:
> 3

admin:reports_v1 - Allows the administrators of Google Apps customers to fetch reports about the usage, collaboration, security and risk for their users.


Please select the scope(s) you'd like to grant gShell permission to:

[ ] 0	All - All scopes in this list.
[ ] 1	https://www.googleapis.com/auth/admin.reports.audit.readonly - View audit reports of Google Apps for your domain
[ ] 2	https://www.googleapis.com/auth/admin.reports.usage.readonly - View usage reports of Google Apps for your domain

Enter your choices, separated by commas:
> 1,2

admin:reports_v1 - Allows the administrators of Google Apps customers to fetch re
ports about the usage, collaboration, security and risk for their users.


Please confirm the scope(s) you'd like to grant gShell permission to:

[ ] 0	All - All scopes in this list.
[√] 1	https://www.googleapis.com/auth/admin.reports.audit.readonly - View audit r
eports of Google Apps for your domain
[√] 2	https://www.googleapis.com/auth/admin.reports.usage.readonly - View usage r
eports of Google Apps for your domain

Toggle your choices separated by commas or hit [enter] to finish and authenticate
:

>
```

#####Description
In this example, the user has set it up so that the user they authenticate against will only have permissions for the Reports API. They provided scopes 1 and 2 as their required scopes, but they could have used 0 since that there are only two scopes in this case.

#####Output

##See Also
