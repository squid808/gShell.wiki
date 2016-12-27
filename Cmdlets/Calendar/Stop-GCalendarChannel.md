# Stop-GCalendarChannel
## SYNOPSIS
Stop watching resources through this channel

## SYNTAX

```
Stop-GCalendarChannel [[-ChannelBody] <Channel>] [-StandardQueryParams <StandardQueryParameters>]
 [-GAuthId <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Stop watching resources through this channel

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Stop-GCalendarChannel -ChannelBody $SomeChannelObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -ChannelBody
A ChannelBody object

```yaml
Type: Channel
Parameter Sets: (All)
Aliases: 

Required: False
Position: 0
Default value: 
Accept pipeline input: True (ByPropertyName, ByValue)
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

### Google.Apis.Calendar.v3.Data.Channel
A ChannelBody object

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Calendar API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Stop-GCalendarChannel)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)


