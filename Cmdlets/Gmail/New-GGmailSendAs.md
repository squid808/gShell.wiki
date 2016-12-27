# New-GGmailSendAs
## SYNOPSIS
Creates a custom "from" send-as alias.
If an SMTP MSA is specified, Gmail will attempt to connect to the SMTP service to validate the configuration before creating the alias.
If ownership verification is required for the alias, a message will be sent to the email address and the resource's verification status will be set to pending; otherwise, the resource will be created with verification status set to accepted.
If a signature is provided, Gmail will sanitize the HTML before saving it with the alias.

## SYNTAX

```
New-GGmailSendAs [-UserId] <String> [[-SendAsBody] <SendAs>] [-TargetUserEmail <String>]
 [-StandardQueryParams <StandardQueryParameters>] [-GAuthId <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Creates a custom "from" send-as alias.
If an SMTP MSA is specified, Gmail will attempt to connect to the SMTP service to validate the configuration before creating the alias.
If ownership verification is required for the alias, a message will be sent to the email address and the resource's verification status will be set to pending; otherwise, the resource will be created with verification status set to accepted.
If a signature is provided, Gmail will sanitize the HTML before saving it with the alias.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\>New-GGmailSendAs -UserId $SomeUserIdString -SendAsBody $SomeSendAsObj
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

### -SendAsBody
Settings associated with a send-as alias, which can be either the primary login address associated with the account or a custom "from" address.
Send-as aliases correspond to the "Send Mail As" feature in the web interface.

```yaml
Type: SendAs
Parameter Sets: (All)
Aliases: 

Required: False
Position: 2
Default value: 
Accept pipeline input: True (ByPropertyName, ByValue)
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

### Google.Apis.Gmail.v1.Data.SendAs
Settings associated with a send-as alias, which can be either the primary login address associated with the account or a custom "from" address.
Send-as aliases correspond to the "Send Mail As" feature in the web interface.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Gmail API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GGmailSendAs)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)


