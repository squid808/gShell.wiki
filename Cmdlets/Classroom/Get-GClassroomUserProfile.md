# Get-GClassroomUserProfile
## SYNOPSIS
Returns a user profile.
This method returns the following error codes: * \`PERMISSION_DENIED\` if the requesting user is not permitted to access this user profile or if no profile exists with the requested ID or for access errors.

## SYNTAX

```
Get-GClassroomUserProfile [-UserId] <String> [-StandardQueryParams <StandardQueryParameters>]
 [-GAuthId <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Returns a user profile.
This method returns the following error codes: * \`PERMISSION_DENIED\` if the requesting user is not permitted to access this user profile or if no profile exists with the requested ID or for access errors.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Get-GClassroomUserProfile -UserId $SomeUserIdString
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -UserId
Identifier of the profile to return.
The identifier can be one of the following: * the numeric identifier for the user * the email address of the user * the string literal \`"me"\`, indicating the requesting user

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: True
Position: 0
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -StandardQueryParams
A Standard Query Parameters Object.

```yaml
Type: StandardQueryParameters
Parameter Sets: (All)
Aliases: 

Required: False
Position: Named
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -GAuthId
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: Named
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

## INPUTS

### System.String
Identifier of the profile to return.
The identifier can be one of the following: * the numeric identifier for the user * the email address of the user * the string literal \`"me"\`, indicating the requesting user

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Classroom API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Get-GClassroomUserProfile)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)


