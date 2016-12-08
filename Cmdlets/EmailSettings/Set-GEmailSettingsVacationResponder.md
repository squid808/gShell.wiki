# Set-GEmailSettingsVacationResponder

### [<font color="darkred">Warning: This API is deprecated and will be turned down on July 7, 2017. Migrate to the Gmail API as soon as possible to avoid disruptions to your application.</font>](https://developers.google.com/admin-sdk/email-settings/)

## SYNOPSIS
Update Google Mail vacation-responder settings.

## SYNTAX

```
Set-GEmailSettingsVacationResponder [-UserName] <String> [-ContactsOnly] <Boolean> [[-DomainOnly] <Boolean>]
 [-Enable] <Boolean> [-EndDate] <DateTime> [-Message] <String> [-StartDate] <DateTime> [-Subject] <String>
 [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Update Google Mail vacation-responder settings.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Get-GEmailSettingsVacationResponder -UserName $SomeUserNameString -ContactsOnly $SomeContactsOnlyBool
              -Enable $SomeEnableBool -EndDate $SomeEndDateTimeObject -Message $SomeMessageString -StartDate $SomeStartDateTimeObject -Subject $SomeSubjectString
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -UserName
The target Google Apps user.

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

### -ContactsOnly
Whether to only send the autoresponse to known contacts.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases: 

Required: True
Position: 2
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -DomainOnly
Whether to only send the autoresponse to users in the same primary domain as the user taking the vacation.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases: 

Required: False
Position: 3
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -Enable
Whether to enable the vacation-responder.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases: 

Required: True
Position: 4
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -EndDate
The last day until which vacation responder is enabled for the user.
In this version of the API, the endDate is the UTC timezone, not the user's timezone.
Also see the startDate property.

```yaml
Type: DateTime
Parameter Sets: (All)
Aliases: 

Required: True
Position: 5
Default value: 1/1/0001 12:00:00 AM
Accept pipeline input: False
Accept wildcard characters: False
```

### -Message
The message body of the vacation-responder autoresponse.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: True
Position: 6
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -StartDate
The first day when the vacation responder was enabled for the user.
In this version of the API, the startDate is in the UTC timezone, not the user's timezone.
Also see the endDate property.

```yaml
Type: DateTime
Parameter Sets: (All)
Aliases: 

Required: True
Position: 7
Default value: 1/1/0001 12:00:00 AM
Accept pipeline input: False
Accept wildcard characters: False
```

### -Subject
The subject line of the vacation-responder autoresponse.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: True
Position: 8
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

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Email Settings API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Get-GEmailSettingsVacationResponder)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

