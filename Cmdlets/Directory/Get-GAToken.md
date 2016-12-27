# Get-GAToken
## SYNOPSIS
Get information about an access token issued by a user.

## SYNTAX

### One (Default)
```
Get-GAToken [-UserKey] <String> [-ClientId] <String> [-StandardQueryParams <StandardQueryParameters>]
 [-GAuthId <String>] [-WhatIf] [-Confirm]
```

### List
```
Get-GAToken [-UserKey] <String> [-All] [-StandardQueryParams <StandardQueryParameters>] [-GAuthId <String>]
 [-WhatIf] [-Confirm]
```

## DESCRIPTION
Get information about an access token issued by a user.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Get-GAToken -UserKey $SomeUserKeyString -ClientId $SomeClientIdString
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

### ----------  EXAMPLE 2  ----------
```
PS C:\> Get-GAToken -UserKey $SomeUserKeyString -All
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -UserKey
Identifies the user in the API request.
The value can be the user's primary email address, alias email address, or unique user ID.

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

### -ClientId
The Client ID of the application the token is issued to.

```yaml
Type: String
Parameter Sets: One
Aliases: 

Required: True
Position: 2
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -All
A switch to list all results.

```yaml
Type: SwitchParameter
Parameter Sets: List
Aliases: 

Required: False
Position: 3
Default value: False
Accept pipeline input: False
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
Identifies the user in the API request.
The value can be the user's primary email address, alias email address, or unique user ID.

### System.String
The Client ID of the application the token is issued to.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Get-GAToken)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)


