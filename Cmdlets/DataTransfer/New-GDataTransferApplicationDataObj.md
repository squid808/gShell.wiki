# New-GDataTransferApplicationDataObj
## SYNOPSIS
Creates a new DataTransfer API ApplicationDataTransfer object.

## SYNTAX

```
New-GDataTransferApplicationDataObj [[-ApplicationId] <Int64>]
 [[-ApplicationTransferParams] <System.Collections.Generic.IList`1[Google.Apis.admin.DataTransfer.datatransfer_v1.Data.ApplicationTransferParam]>]
 [[-ApplicationTransferStatus] <ApplicationTransferStatusEnum>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
This provides a Cmdlet-Based approach to creating a ApplicationDataTransfer object which may be required as a parameter for some other Cmdlets in the DataTransfer API category.

You could alternately create this object by calling New-Object -TypeName Google.Apis.admin.DataTransfer.datatransfer_v1.Data.ApplicationDataTransfer

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> New-GDataTransferApplicationDataObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -ApplicationId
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

### -ApplicationTransferParams
The transfer parameters for the application.
These parameters are used to select the data which will get transfered in context of this application.

```yaml
Type: System.Collections.Generic.IList`1[Google.Apis.admin.DataTransfer.datatransfer_v1.Data.ApplicationTransferParam]
Parameter Sets: (All)
Aliases: 

Required: False
Position: 1
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ApplicationTransferStatus
Current status of transfer for this application.
(Read-only)

Possible values: completed, failed, inProgress, pending

```yaml
Type: ApplicationTransferStatusEnum
Parameter Sets: (All)
Aliases: 
Accepted values: completed, failed, inProgress, pending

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

### System.Collections.Generic.IList`1[[Google.Apis.admin.DataTransfer.datatransfer_v1.Data.ApplicationTransferParam, gShell, Version=0.0.9.0, Culture=neutral, PublicKeyToken=null]]
The transfer parameters for the application.
These parameters are used to select the data which will get transfered in context of this application.

### gShell.Cmdlets.DataTransfer.ApplicationTransferStatusEnum
Current status of transfer for this application.
(Read-only)

## OUTPUTS

### Google.Apis.admin.DataTransfer.datatransfer_v1.Data.ApplicationDataTransfer

## NOTES
Part of the gShell Project, relating to the Google DataTransfer API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GDataTransferApplicationDataObj)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

