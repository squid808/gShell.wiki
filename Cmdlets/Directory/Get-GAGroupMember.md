# Get-GAGroupMember
## SYNOPSIS
Retrieve Group Member

## SYNTAX

### Group (Default)
```
Get-GAGroupMember [-GroupName] <String> [-Members] [-Managers] [-Owners]
 [-StandardQueryParams <StandardQueryParameters>] [-GAuthId <String>] [-WhatIf] [-Confirm]
```

### User
```
Get-GAGroupMember [-GroupName] <String> [[-UserName] <String>] [-StandardQueryParams <StandardQueryParameters>]
 [-GAuthId <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Retrieve Group Member

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Get-GAGroupMember -GroupName $SomeGroupNameString
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

### ----------  EXAMPLE 2  ----------
```
PS C:\> Get-GAGroupMember -GroupName $SomeGroupNameString -UserName $SomeUserNameString
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -GroupName
Email or immutable Id of the group

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: True
Position: 0
Default value: 
Accept pipeline input: True (ByPropertyName, ByValue)
Accept wildcard characters: False
```

### -UserName
Email or immutable Id of the member

```yaml
Type: String
Parameter Sets: User
Aliases: 

Required: False
Position: 1
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -Members
Include members in the results.

```yaml
Type: SwitchParameter
Parameter Sets: Group
Aliases: 

Required: False
Position: 1
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Managers
Include managers in the results.

```yaml
Type: SwitchParameter
Parameter Sets: Group
Aliases: 

Required: False
Position: 2
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Owners
Include owners in the results.

```yaml
Type: SwitchParameter
Parameter Sets: Group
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
Email or immutable Id of the group

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Get-GAGroupMember)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)


