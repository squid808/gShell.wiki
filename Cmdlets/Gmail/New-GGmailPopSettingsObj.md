# New-GGmailPopSettingsObj
## SYNOPSIS
Creates a new Gmail API PopSettings object.

## SYNTAX

```
New-GGmailPopSettingsObj [[-AccessWindow] <String>] [[-Disposition] <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
This provides a Cmdlet-Based approach to creating a PopSettings object which may be required as a parameter for some other Cmdlets in the Gmail API category.

You could alternately create this object by calling New-Object -TypeName Google.Apis.Gmail.v1.Data.PopSettings

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\>New-GGmailPopSettingsObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -AccessWindow
The range of messages which are accessible via POP.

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

### -Disposition
The action that will be executed on a message after it has been fetched via POP.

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

## INPUTS

### System.String
The range of messages which are accessible via POP.

### System.String
The action that will be executed on a message after it has been fetched via POP.

## OUTPUTS

### Google.Apis.Gmail.v1.Data.PopSettings

## NOTES
Part of the gShell Project, relating to the Google Gmail API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GGmailPopSettingsObj)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)


