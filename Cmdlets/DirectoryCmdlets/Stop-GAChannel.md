# Stop-GAChannel
## SYNOPSIS
Stop watching resources through this channel

## SYNTAX

```
Stop-GAChannel [-Id] <String> [-ResourceId] <String> [-Force] [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Stop watching resources through this channel

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Stop-GAChannel -Id $SomeIdString -ResourceId $SomeResourceIdString
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -Id
A UUID or similar unique string that identifies this channel.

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

### -ResourceId
An opaque ID that identifies the resource being watched on this channel.
Stable across different API versions.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: True
Position: 1
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Force
A switch to run the cmdlet without prompting.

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
A UUID or similar unique string that identifies this channel.

### System.String
An opaque ID that identifies the resource being watched on this channel.
Stable across different API versions.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Stop-GAChannels)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

