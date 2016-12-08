# Remove-GSharedContact
## SYNOPSIS
Delete a shared contact.

## SYNTAX

```
Remove-GSharedContact [-ContactObj] <Contact> [-Force] [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Delete a shared contact.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Remove-GSharedContact -ContactObj $SomeContactObject
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

### ----------  EXAMPLE 2  ----------
```
PS C:\> Get-GSharedContact -Id $SomeIdString | Remove-GSharedContact
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -ContactObj
A Google API Contact object to be deleted.

```yaml
Type: Contact
Parameter Sets: (All)
Aliases: 

Required: True
Position: 0
Default value: 
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -Force
A switch to run the cmdlet without prompting

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: 

Required: False
Position: 2
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Domain
{{Fill Domain Description}}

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

### Google.Apis.admin.Sharedcontacts.sharedcontacts_v3.Data.Contact
A Google API Contact object to be deleted.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Shared Contacts API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Remove-GSharedContact)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

