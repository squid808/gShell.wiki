# New-GGroupssettingsObj
## SYNOPSIS
Creates a new Groupssettings API Groups object.

## SYNTAX

```
New-GGroupssettingsObj [[-AllowExternalMembers] <String>] [[-AllowGoogleCommunication] <String>]
 [[-AllowWebPosting] <String>] [[-ArchiveOnly] <String>] [[-CustomReplyTo] <String>]
 [[-DefaultMessageDenyNotificationText] <String>] [[-Description] <String>] [[-Email] <String>]
 [[-IncludeInGlobalAddressList] <String>] [[-IsArchived] <String>] [[-MaxMessageBytes] <Int32>]
 [[-MembersCanPostAsTheGroup] <String>] [[-MessageDisplayFont] <String>] [[-MessageModerationLevel] <String>]
 [[-Name] <String>] [[-PrimaryLanguage] <String>] [[-ReplyTo] <String>]
 [[-SendMessageDenyNotification] <String>] [[-ShowInGroupDirectory] <String>] [[-SpamModerationLevel] <String>]
 [[-WhoCanAdd] <String>] [[-WhoCanContactOwner] <String>] [[-WhoCanInvite] <String>] [[-WhoCanJoin] <String>]
 [[-WhoCanLeaveGroup] <String>] [[-WhoCanPostMessage] <String>] [[-WhoCanViewGroup] <String>]
 [[-WhoCanViewMembership] <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
This provides a Cmdlet-Based approach to creating a Groups object which may be required as a parameter for some other Cmdlets in the Groupssettings API category.

You could alternately create this object by calling New-Object -TypeName Google.Apis.Groupssettings.v1.Data.Groups

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> New-GGroupssettingsObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -AllowExternalMembers
Are external members allowed to join the group.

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

### -AllowGoogleCommunication
Is google allowed to contact admins.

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

### -AllowWebPosting
If posting from web is allowed.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 2
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ArchiveOnly
If the group is archive only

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

### -CustomReplyTo
Default email to which reply to any message should go.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 4
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -DefaultMessageDenyNotificationText
Default message deny notification message

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 5
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Description
Description of the group

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 6
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Email
Email id of the group

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 7
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -IncludeInGlobalAddressList
If this groups should be included in global address list or not.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 8
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -IsArchived
If the contents of the group are archived.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 9
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -MaxMessageBytes
Maximum message size allowed.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases: 

Required: False
Position: 10
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -MembersCanPostAsTheGroup
Can members post using the group email address.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 11
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -MessageDisplayFont
Default message display font.
Possible values are: DEFAULT_FONT FIXED_WIDTH_FONT

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 12
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -MessageModerationLevel
Moderation level for messages.
Possible values are: MODERATE_ALL_MESSAGES MODERATE_NON_MEMBERS MODERATE_NEW_MEMBERS MODERATE_NONE

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 13
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Name
Name of the Group

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 14
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -PrimaryLanguage
Primary language for the group.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 15
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ReplyTo
Whome should the default reply to a message go to.
Possible values are: REPLY_TO_CUSTOM REPLY_TO_SENDER REPLY_TO_LIST REPLY_TO_OWNER REPLY_TO_IGNORE REPLY_TO_MANAGERS

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 16
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -SendMessageDenyNotification
Should the member be notified if his message is denied by owner.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 17
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ShowInGroupDirectory
Is the group listed in groups directory

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 18
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -SpamModerationLevel
Moderation level for messages detected as spam.
Possible values are: ALLOW MODERATE SILENTLY_MODERATE REJECT

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 19
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -WhoCanAdd
Permissions to add members.
Possible values are: ALL_MANAGERS_CAN_ADD ALL_MEMBERS_CAN_ADD NONE_CAN_ADD

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 20
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -WhoCanContactOwner
Permission to contact owner of the group via web UI.
Possible values are: ANYONE_CAN_CONTACT ALL_IN_DOMAIN_CAN_CONTACT ALL_MEMBERS_CAN_CONTACT ALL_MANAGERS_CAN_CONTACT

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 21
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -WhoCanInvite
Permissions to invite members.
Possible values are: ALL_MEMBERS_CAN_INVITE ALL_MANAGERS_CAN_INVITE NONE_CAN_INVITE

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 22
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -WhoCanJoin
Permissions to join the group.
Possible values are: ANYONE_CAN_JOIN ALL_IN_DOMAIN_CAN_JOIN INVITED_CAN_JOIN CAN_REQUEST_TO_JOIN

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 23
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -WhoCanLeaveGroup
Permission to leave the group.
Possible values are: ALL_MANAGERS_CAN_LEAVE ALL_MEMBERS_CAN_LEAVE NONE_CAN_LEAVE

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 24
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -WhoCanPostMessage
Permissions to post messages to the group.
Possible values are: NONE_CAN_POST ALL_MANAGERS_CAN_POST ALL_MEMBERS_CAN_POST ALL_IN_DOMAIN_CAN_POST ANYONE_CAN_POST

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 25
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -WhoCanViewGroup
Permissions to view group.
Possible values are: ANYONE_CAN_VIEW ALL_IN_DOMAIN_CAN_VIEW ALL_MEMBERS_CAN_VIEW ALL_MANAGERS_CAN_VIEW

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 26
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -WhoCanViewMembership
Permissions to view membership.
Possible values are: ALL_IN_DOMAIN_CAN_VIEW ALL_MEMBERS_CAN_VIEW ALL_MANAGERS_CAN_VIEW

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: 27
Default value: 
Accept pipeline input: True (ByPropertyName)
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
Are external members allowed to join the group.

### System.String
Is google allowed to contact admins.

### System.String
If posting from web is allowed.

### System.String
If the group is archive only

### System.String
Default email to which reply to any message should go.

### System.String
Default message deny notification message

### System.String
Description of the group

### System.String
Email id of the group

### System.String
If this groups should be included in global address list or not.

### System.String
If the contents of the group are archived.

### System.Int32
Maximum message size allowed.

### System.String
Can members post using the group email address.

### System.String
Default message display font.
Possible values are: DEFAULT_FONT FIXED_WIDTH_FONT

### System.String
Moderation level for messages.
Possible values are: MODERATE_ALL_MESSAGES MODERATE_NON_MEMBERS MODERATE_NEW_MEMBERS MODERATE_NONE

### System.String
Name of the Group

### System.String
Primary language for the group.

### System.String
Whome should the default reply to a message go to.
Possible values are: REPLY_TO_CUSTOM REPLY_TO_SENDER REPLY_TO_LIST REPLY_TO_OWNER REPLY_TO_IGNORE REPLY_TO_MANAGERS

### System.String
Should the member be notified if his message is denied by owner.

### System.String
Is the group listed in groups directory

### System.String
Moderation level for messages detected as spam.
Possible values are: ALLOW MODERATE SILENTLY_MODERATE REJECT

### System.String
Permissions to add members.
Possible values are: ALL_MANAGERS_CAN_ADD ALL_MEMBERS_CAN_ADD NONE_CAN_ADD

### System.String
Permission to contact owner of the group via web UI.
Possible values are: ANYONE_CAN_CONTACT ALL_IN_DOMAIN_CAN_CONTACT ALL_MEMBERS_CAN_CONTACT ALL_MANAGERS_CAN_CONTACT

### System.String
Permissions to invite members.
Possible values are: ALL_MEMBERS_CAN_INVITE ALL_MANAGERS_CAN_INVITE NONE_CAN_INVITE

### System.String
Permissions to join the group.
Possible values are: ANYONE_CAN_JOIN ALL_IN_DOMAIN_CAN_JOIN INVITED_CAN_JOIN CAN_REQUEST_TO_JOIN

### System.String
Permission to leave the group.
Possible values are: ALL_MANAGERS_CAN_LEAVE ALL_MEMBERS_CAN_LEAVE NONE_CAN_LEAVE

### System.String
Permissions to post messages to the group.
Possible values are: NONE_CAN_POST ALL_MANAGERS_CAN_POST ALL_MEMBERS_CAN_POST ALL_IN_DOMAIN_CAN_POST ANYONE_CAN_POST

### System.String
Permissions to view group.
Possible values are: ANYONE_CAN_VIEW ALL_IN_DOMAIN_CAN_VIEW ALL_MEMBERS_CAN_VIEW ALL_MANAGERS_CAN_VIEW

### System.String
Permissions to view membership.
Possible values are: ALL_IN_DOMAIN_CAN_VIEW ALL_MEMBERS_CAN_VIEW ALL_MANAGERS_CAN_VIEW

## OUTPUTS

### Google.Apis.Groupssettings.v1.Data.Groups

## NOTES
Part of the gShell Project, relating to the Google Groupssettings API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GGroupssettingsObj)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

