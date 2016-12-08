# Set-GSharedContact
## SYNOPSIS
Update a shared contact.

## SYNTAX

```
Set-GSharedContact [-ContactObj] <Contact> [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Update a shared contact.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Set-GSharedContact -ContactObj $SomeContactObject
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -ContactObj
A Shared Contact object.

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
A Shared Contact object.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Shared Contacts API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Set-GSharedContact)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

