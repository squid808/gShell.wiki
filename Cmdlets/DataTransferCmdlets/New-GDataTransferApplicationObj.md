# New-GDataTransferApplicationObj
## SYNOPSIS
Creates a new DataTransfer API Application object.

## SYNTAX

```
New-GDataTransferApplicationObj [[-Id] <Int64>] [[-Name] <String>]
 [[-TransferParams] <System.Collections.Generic.IList`1[Google.Apis.admin.DataTransfer.datatransfer_v1.Data.ApplicationTransferParam]>]
 [-WhatIf] [-Confirm]
```

## DESCRIPTION
This provides a Cmdlet-Based approach to creating a Application object which may be required as a parameter for some other Cmdlets in the DataTransfer API category.

You could alternately create this object by calling New-Object -TypeName Google.Apis.admin.DataTransfer.datatransfer_v1.Data.Application

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> New-GDataTransferApplicationObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -Id
The application's ID.

```yaml
Type: Int64
Parameter Sets: (All)
Aliases: 

Required: False
Position: 0
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Name
The application's name.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 1
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -TransferParams
The list of all possible transfer parameters for this application.
These parameters can be used to select the data of the user in this application to be transfered.

```yaml
Type: System.Collections.Generic.IList`1[Google.Apis.admin.DataTransfer.datatransfer_v1.Data.ApplicationTransferParam]
Parameter Sets: (All)
Aliases: 

Required: False
Position: 2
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

### System.Int64
The application's ID.

### System.String
The application's name.

### System.Collections.Generic.IList`1[[Google.Apis.admin.DataTransfer.datatransfer_v1.Data.ApplicationTransferParam, gShell, Version=0.0.9.0, Culture=neutral, PublicKeyToken=null]]
The list of all possible transfer parameters for this application.
These parameters can be used to select the data of the user in this application to be transfered.

## OUTPUTS

### Google.Apis.admin.DataTransfer.datatransfer_v1.Data.Application

## NOTES
Part of the gShell Project, relating to the Google DataTransfer API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GDataTransferApplicationObj)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

