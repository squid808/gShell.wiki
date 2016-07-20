# Set-GShellClientSecrets
## SYNOPSIS
Set or update the client secrets used by gShell.

## SYNTAX

```
Set-GShellClientSecrets [-ClientId] <String> [-ClientSecret] <String> [-WhatIf] [-Confirm]
```

## DESCRIPTION
Set or update the client secrets used by gShell.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Set-gShellClientSecrets -ClientId "sfalskdhflaksdf23234-adsfpkasdgalskjdf.apps.googleusercontent.com" -ClientSecret "a235fbdosidhf3f8dSDfwefo"
```

The clientID and clientSecret in this example are gibberish used for the sake of the example.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -ClientId
The ClientID provided in the project's APIs & auth section in the Google Developer's Console.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 0
Default value:
Accept pipeline input: False
Accept wildcard characters: False
```

### -ClientSecret
The ClientSecret provided in the project's APIs & auth section in the Google Developer's Console.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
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

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Drive API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Set-GShellClientSecrets)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)
