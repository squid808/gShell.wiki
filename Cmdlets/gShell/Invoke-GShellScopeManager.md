# Invoke-ScopeManager
## SYNOPSIS
Run the interactive wizard for choosing an API's scopes.

## SYNTAX

```
Invoke-ScopeManager [[-ApiName] <String>] [[-ApiVersion] <String>] [[-PreSelectScopes] <ScopeSelectionTypes>]
 [-WhatIf] [-Confirm]
```

## DESCRIPTION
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


## EXAMPLES

### ----------  EXAMPLE 1  ----------
Note: In PowerShell the text is colored for easy viewing.

```powershell
PS C:\> Invoke-ScopeManager
Please choose an API to explore its scope options:

[1]	calendar:v3
[2]	classroom:v1
[3]	admin:datatransfer_v1
[4]	admin:directory_v1
[5]	drive:v3
[6]	gmail:v1
[7]	groupsmigration:v1
[8]	groupssettings:v1
[9]	licensing:v1
[10]	admin:reports_v1
[11]	reseller:v1

Enter the number of your choice:
PS C:\> 10
```
```powershell
admin:reports_v1 - Allows the administrators of Google Apps customers to fetch reports about the usage, collaboration, security and risk for their users.

Please select the scope(s) you'd like to grant gShell permission to:

[ ] 0	All - All scopes in this list.
[ ] 1	https://www.googleapis.com/auth/admin.reports.audit.readonly - View audit reports of Google Apps for your domain
[ ] 2	https://www.googleapis.com/auth/admin.reports.usage.readonly - View usage reports of Google Apps for your domain

Enter your choices, separated by commas:
PS C:\> 1,2
```
```powershell
admin:reports_v1 - Allows the administrators of Google Apps customers to fetch reports about the usage, collaboration, security and risk for their users.

Please confirm the scope(s) you'd like to grant gShell permission to:

[ ] 0	All - All scopes in this list.
[√] 1	https://www.googleapis.com/auth/admin.reports.audit.readonly - View audit reports of Google Apps for your domain
[√] 2	https://www.googleapis.com/auth/admin.reports.usage.readonly - View usage reports of Google Apps for your domain

Toggle your choices separated by commas or hit [enter] to finish and authenticate
:

PS C:\>
```

In this example, the user has set it up so that the user they authenticate against will only have permissions for the Reports API. They provided scopes 1 and 2 as their required scopes, but they could have used 0 since that there are only two scopes in this case.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

### ----------  EXAMPLE 2  ----------
```powershell
PS C:\> Invoke-ScopeManager -ApiName admin -ApiVersion reports_v1 -PreSelectScopes ReadOnly
```

In this example, the user has set it up so that the user they authenticate against will only have read-only permissions for the Reports API. They explicitly provided the API name, version and scope types.

## PARAMETERS

### -ApiName
The API for which you would like to set or update the scopes.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 0
Default value:
Accept pipeline input: False
Accept wildcard characters: False
```

### -ApiVersion
The API version for which you would like to set or update the scopes.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value:
Accept pipeline input: False
Accept wildcard characters: False
```

### -PreSelectScopes
The type of scopes you would like to preselect.
Options are None, All, ReadOnly, or ReadWrite

Possible values: None, All, ReadOnly, ReadWrite

```yaml
Type: ScopeSelectionTypes
Parameter Sets: (All)
Aliases:
Accepted values: None, All, ReadOnly, ReadWrite

Required: False
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Confirm
{{Fill Confirm Description}}

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: cf

Required: False
Position: Named
Default value:
Accept pipeline input: False
Accept wildcard characters: False
```

### -WhatIf
{{Fill WhatIf Description}}

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: wi

Required: False
Position: Named
Default value:
Accept pipeline input: False
Accept wildcard characters: False
```

## INPUTS

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Drive API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Invoke-ScopeManager)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)
