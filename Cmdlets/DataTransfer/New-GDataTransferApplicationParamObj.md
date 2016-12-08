# New-GDataTransferApplicationParamObj
## SYNOPSIS
Creates a new DataTransfer API ApplicationTransferParam object.

## SYNTAX

```
New-GDataTransferApplicationParamObj [[-Key] <String>]
 [[-Value] <System.Collections.Generic.IList`1[System.String]>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
This provides a Cmdlet-Based approach to creating a ApplicationTransferParam object which may be required as a parameter for some other Cmdlets in the DataTransfer API category.

You could alternately create this object by calling New-Object -TypeName Google.Apis.admin.DataTransfer.datatransfer_v1.Data.ApplicationTransferParam

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> New-GDataTransferApplicationParamObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -Key
The type of the transfer parameter.
eg: 'PRIVACY_LEVEL'

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 0
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Value
The value of the coressponding transfer parameter.
eg: 'PRIVATE' or 'SHARED'

```yaml
Type: System.Collections.Generic.IList`1[System.String]
Parameter Sets: (All)
Aliases: 

Required: False
Position: 1
Default value: 
Accept pipeline input: True (ByPropertyName)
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
The type of the transfer parameter.
eg: 'PRIVACY_LEVEL'

### System.Collections.Generic.IList`1[[System.String, mscorlib, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089]]
The value of the coressponding transfer parameter.
eg: 'PRIVATE' or 'SHARED'

## OUTPUTS

### Google.Apis.admin.DataTransfer.datatransfer_v1.Data.ApplicationTransferParam

## NOTES
Part of the gShell Project, relating to the Google DataTransfer API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GDataTransferApplicationParamObj)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

