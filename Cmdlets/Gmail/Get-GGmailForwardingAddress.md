# Get-GGmailForwardingAddress
## SYNOPSIS
Gets one or all forwarding addresses for the specified account.

## SYNTAX

### One (Default)
```
Get-GGmailForwardingAddress [-UserId] <String> [-ForwardingEmail] <String> [-TargetUserEmail <String>]
 [-StandardQueryParams <StandardQueryParameters>] [-GAuthId <String>] [-WhatIf] [-Confirm]
```

### List
```
Get-GGmailForwardingAddress [-UserId] <String> [-All] [-TargetUserEmail <String>]
 [-StandardQueryParams <StandardQueryParameters>] [-GAuthId <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Gets one or all forwarding addresses for the specified account.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\>Get-GGmailForwardingAddress -UserId $SomeUserIdString -ForwardingEmail $SomeForwardingEmailString
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

### ----------  EXAMPLE 2  ----------
```
PS C:\>Get-GGmailForwardingAddress -UserId $SomeUserIdString -All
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

### -ForwardingEmail
The forwarding address to be retrieved.

```yaml
Type: String
Parameter Sets: One
Aliases: 

Required: True
Position: 1
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -All
A switch to list all results.

```yaml
Type: SwitchParameter
Parameter Sets: List
Aliases: 

Required: True
Position: 1
Default value: False
Accept pipeline input: False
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

### System.String
The forwarding address to be retrieved.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Gmail API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Get-GGmailForwardingAddress)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)


