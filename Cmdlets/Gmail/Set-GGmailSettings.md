# Set-GGmailSettings
## SYNOPSIS
Sets one or more settings for the specified account.

## SYNTAX

```
Set-GGmailSettings [-UserId] <String> [[-AutoForwardingBody] <AutoForwarding>] [[-ImapBody] <ImapSettings>]
 [[-PopBody] <PopSettings>] [[-VacationBody] <VacationSettings>] [-TargetUserEmail <String>]
 [-StandardQueryParams <StandardQueryParameters>] [-GAuthId <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Sets one or more settings for the specified account.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\>Set-GGmailSettings -UserId $SomeUserIdString -UserId
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

### ----------  EXAMPLE 2  ----------
```
PS C:\>Set-GGmailSettings -UserId $SomeUserIdString -All
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -UserId
User's email address.
The special value "me" can be used to indicate the authenticated user.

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

### -AutoForwardingBody
Updates the auto-forwarding setting for the specified account.

```yaml
Type: AutoForwarding
Parameter Sets: (All)
Aliases: 

Required: False
Position: 1
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ImapBody
Updates IMAP settings.

```yaml
Type: ImapSettings
Parameter Sets: (All)
Aliases: 

Required: False
Position: 2
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -PopBody
Updates POP settings.

```yaml
Type: PopSettings
Parameter Sets: (All)
Aliases: 

Required: False
Position: 3
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -VacationBody
Updates vacation responder settings.

```yaml
Type: VacationSettings
Parameter Sets: (All)
Aliases: 

Required: False
Position: 4
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -TargetUserEmail
The email account to be targeted by the service account.

```yaml
Type: String
Parameter Sets: (All)
Aliases: ServiceAccountTarget

Required: False
Position: Named
Default value: 
Accept pipeline input: False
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

### System.String
User's email address.
The special value "me" can be used to indicate the authenticated user.

### Google.Apis.Gmail.v1.Data.AutoForwarding
Updates the auto-forwarding setting for the specified account.

### Google.Apis.Gmail.v1.Data.ImapSettings
Updates IMAP settings.

### Google.Apis.Gmail.v1.Data.PopSettings
Updates POP settings.

### Google.Apis.Gmail.v1.Data.VacationSettings
Updates vacation responder settings.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Gmail API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Set-GGmailSettings)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)


