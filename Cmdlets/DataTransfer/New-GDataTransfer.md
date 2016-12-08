# New-GDataTransfer
## SYNOPSIS
Inserts a data transfer request.

## SYNTAX

```
New-GDataTransfer [[-DataTransferBody] <DataTransfer>] [-TargetUserEmail <String>] [-Domain <String>] [-WhatIf]
 [-Confirm]
```

## DESCRIPTION
Inserts a data transfer request.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> New-GDataTransfer -DataTransferBody $SomeDataTransferObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -DataTransferBody
The JSON template for a DataTransfer resource.

```yaml
Type: DataTransfer
Parameter Sets: (All)
Aliases: 

Required: False
Position: 0
Default value: 
Accept pipeline input: True (ByPropertyName, ByValue)
Accept wildcard characters: False
```

### -TargetUserEmail
The email account to be targeted by the service account.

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

### Google.Apis.admin.DataTransfer.datatransfer_v1.Data.DataTransfer
The JSON template for a DataTransfer resource.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google DataTransfer API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GDataTransfer)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

