# Get-GANotification
## SYNOPSIS
Retrieves a notification.

## SYNTAX

### One (Default)
```
Get-GANotification [[-Customer] <String>] [-NotificationId] <String> [[-Language] <String>]
 [-StandardQueryParams <StandardQueryParameters>] [-GAuthId <String>] [-WhatIf] [-Confirm]
```

### List
```
Get-GANotification [[-Customer] <String>] [-All] [[-Language] <String>] [[-MaxResults] <Int32>]
 [-StandardQueryParams <StandardQueryParameters>] [-GAuthId <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Retrieves a notification.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Get-GANotification -Customer $SomeCustomerString -NotificationId $SomeNotificationIdString
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

### ----------  EXAMPLE 2  ----------
```
PS C:\> Get-GANotifications -Customer $SomeCustomerString -All
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -Customer
The unique ID for the customer's Google account.
The customerId is also returned as part of the Users resource.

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

### -NotificationId
The unique ID of the notification.

```yaml
Type: String
Parameter Sets: One
Aliases: 

Required: True
Position: 2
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

Required: False
Position: 2
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Language
The ISO 639-1 code of the language notifications are returned in.
The default is English (en).

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 3
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -MaxResults
Maximum number of notifications to return per page.
The default is 100.

```yaml
Type: Int32
Parameter Sets: List
Aliases: 

Required: False
Position: 4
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
The unique ID for the customer's Google account.
The customerId is also returned as part of the Users resource.

### System.String
The unique ID of the notification.

### System.String
The ISO 639-1 code of the language notifications are returned in.
The default is English (en).

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Get-GANotification)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)


