# New-GARole
## SYNOPSIS
Creates a role.

## SYNTAX

```
New-GARole [-Customer] <String> [[-RoleBody] <Role>] [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Creates a role.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> New-GARole -Customer $SomeCustomerString -RoleBody $SomeRoleObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -Customer
Immutable ID of the Google Apps account.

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

### -RoleBody
JSON template for role resource in Directory API.

```yaml
Type: Role
Parameter Sets: (All)
Aliases: 

Required: False
Position: 2
Default value: 
Accept pipeline input: True (ByPropertyName, ByValue)
Accept wildcard characters: False
```

### -Domain
The domain against which this cmdlet should run.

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

### System.String
Immutable ID of the Google Apps account.

### Google.Apis.admin.Directory.directory_v1.Data.Role
JSON template for role resource in Directory API.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GARole)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

