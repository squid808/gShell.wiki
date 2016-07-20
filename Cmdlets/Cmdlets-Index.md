# gShell Cmdlets Index
*Note: cmdlets followed by an asterisk will be removed after version 0.0.9.0*

## This is a list of all Cmdlets available in gShell, sorted by API:
- [gShell](#gshell)
- [Admin Settings](#adminsettings)
- [Calendar](#calendar)
- [Classroom](#classroom)
- [Data Transfer](#datatransfer)
- [Directory](#directory)
- [Discovery](#discovery)
- [Drive](#drive)
- [Email Settings](#emailsettings)
- [Gmail](#gmail)
- [Groups Migration](#groupsmigration)
- [Groups Settings](#groupssettings)
- [Licensing](#licensing)
- [Reports](#reports)
- [Reseller](#reseller)
- [Shared Contacts](#sharedcontacts)

# <a name="gshell"></a>[gShell Cmdlets](https://github.com/squid808/gShell)
## These Cmdlets involve gShell directly and do not interact with the Google APIs
- [Get-GShellClientSecrets](Get-GShellClientSecrets.md)
- [Set-GShellClientSecrets](Set-GShellClientSecrets.md)
- [Remove-GShellClientSecrets](Remove-GShellClientSecrets.md)
- [Get-GShellDomain](Get-GShellDomain.md)
- [Set-GShellDomain](Set-GShellDomain.md)
- [Remove-GShellDomain](Remove-GShellDomain.md)
- [Get-GShellUser](Get-GShellUser.md)
- [Remove-GShellUser](Remove-GShellUser.md)
- [Set-GShellServiceAccount](Set-GShellServiceAccount.md)
- [Set-GShellSettings](Set-GShellSettings.md)
- [Invoke-ScopeManager](Invoke-ScopeManager.md)

# <a name="adminsettings"></a>[Admin Settings Cmdlets](https://developers.google.com/admin-sdk/admin-settings/)
## The Google Apps Admin Settings API allows administrators of Google Apps domains to retrieve and change the settings of their domains in the form of Google Data API feeds.
- [Get-GAdminSettingsAdminSecondaryEmail](Get-GAdminSettingsAdminSecondaryEmail.md)
- [Get-GAdminSettingsCountryCode](Get-GAdminSettingsCountryCode.md)
- [Get-GAdminSettingsCreationTime](Get-GAdminSettingsCreationTime.md)
- [Get-GAdminSettingsCurrentUsers](Get-GAdminSettingsCurrentUsers.md)
- [Get-GAdminSettingsCustomerPin](Get-GAdminSettingsCustomerPin.md)
- [Get-GAdminSettingsDefaultLanguage](Get-GAdminSettingsDefaultLanguage.md)
- [Set-GAdminSettingsDefaultLanguage](Set-GAdminSettingsDefaultLanguage.md)
- [Get-GAdminSettingsEmailGateway](Get-GAdminSettingsEmailGateway.md)
- [Set-GAdminSettingsEmailGateway](Set-GAdminSettingsEmailGateway.md)
- [Get-GAdminSettingsMaximumUsers](Get-GAdminSettingsMaximumUsers.md)
- [Get-GAdminSettingsMxVerificationRecords](Get-GAdminSettingsMxVerificationRecords.md)
- [Set-GAdminSettingsMxVerificationRecords](Set-GAdminSettingsMxVerificationRecords.md)
- [Get-GAdminSettingsOrganizationName](Get-GAdminSettingsOrganizationName.md)
- [Set-GAdminSettingsOrganizationName](Set-GAdminSettingsOrganizationName.md)
- [Get-GAdminSettingsProductVersion](Get-GAdminSettingsProductVersion.md)
- [Get-GAdminSettingsSsoSettings](Get-GAdminSettingsSsoSettings.md)
- [Set-GAdminSettingsSsoSettings](Set-GAdminSettingsSsoSettings.md)
- [Get-GAdminSettingsSsoSigningKey](Get-GAdminSettingsSsoSigningKey.md)
- [Set-GAdminSettingsSsoSigningKey](Set-GAdminSettingsSsoSigningKey.md)
- [Set-GAdminSettingsCustomLogo](Set-GAdminSettingsCustomLogo.md)
- [Set-GAdminSettingsEmailRouting](Set-GAdminSettingsEmailRouting.md)

# <a name="calendar"></a>[Calendar Cmdlets](https://developers.google.com/google-apps/calendar/)
## The Calendar API lets you display, create and modify calendar events as well as work with many other calendar-related objects, such as calendars or access controls.

#### Calendar
- [Get-GCalendar](Get-GCalendar.md)
- [Set-GCalendar](Set-GCalendar.md)
- [New-GCalendar](New-GCalendar.md)
- [Remove-GCalendar](Remove-GCalendar.md)
- [Clear-GCalendar](Clear-GCalendar.md)

#### ACL
- [Get-GCalendarAcl](Get-GCalendarAcl.md)
- [Set-GCalendarAcl](Set-GCalendarAcl.md)
- [New-GCalendarAcl](New-GCalendarAcl.md)
- [Remove-GCalendarAcl](Remove-GCalendarAcl.md)
- [Watch-GCalendarAcl](Watch-GCalendarAcl.md)

#### List
- [Get-GCalendarList](Get-GCalendarList.md)
- [Set-GCalendarList](Set-GCalendarList.md)
- [New-GCalendarList](New-GCalendarList.md)
- [Remove-GCalendarList](Remove-GCalendarList.md)
- [Watch-GCalendarList](Watch-GCalendarList.md)

#### Event
- [Get-GCalendarEvent](Get-GCalendarEvent.md)
- [Set-GCalendarEvent](Set-GCalendarEvent.md)
- [Update-GCalendarEvent](Update-GCalendarEvent.md)
- [New-GCalendarEvent](New-GCalendarEvent.md)
- [Remove-GCalendarEvent](Remove-GCalendarEvent.md)
- [Add-GCalendarEvent](Add-GCalendarEvent.md)
- [Move-GCalendarEvent](Move-GCalendarEvent.md)
- [Import-GCalendarEvent](Import-GCalendarEvent.md)
- [Watch-GCalendarEvent](Watch-GCalendarEvent.md)
- [Get-GCalendarEventInstance](Get-GCalendarEventInstance.md)

#### Other Calendar Cmdlets
- [Get-GCalendarColor](Get-GCalendarColor.md)
- [Get-GCalendarFreebusy](Get-GCalendarFreebusy.md)
- [Get-GCalendarSettings](Get-GCalendarSettings.md)
- [Watch-GCalendarSettings](Watch-GCalendarSettings.md)
- [Stop-GCalendarChannel](Stop-GCalendarChannel.md)

#### Accessory Cmdlets
- [New-GCalendarAclRuleObj](New-GCalendarAclRuleObj.md)
- [New-GCalendarAclRuleScopeDataObj](New-GCalendarAclRuleScopeDataObj.md)
- [New-GCalendarListEntryNotificationSettingsDataObj](New-GCalendarListEntryNotificationSettingsDataObj.md)
- [New-GCalendarListEntryObj](New-GCalendarListEntryObj.md)
- [New-GCalendarNotificationObj](New-GCalendarNotificationObj.md)
- [New-GCalendarObj](New-GCalendarObj.md)
- [New-GCalendarChannelObj](New-GCalendarChannelObj.md)
- [New-GCalendarEventAttachmentObj](New-GCalendarEventAttachmentObj.md)
- [New-GCalendarEventAttendeeObj](New-GCalendarEventAttendeeObj.md)
- [New-GCalendarEventDateTimeObj](New-GCalendarEventDateTimeObj.md)
- [New-GCalendarEventExtendedPropertiesDataObj](New-GCalendarEventExtendedPropertiesDataObj.md)
- [New-GCalendarEventGadgetDataObj](New-GCalendarEventGadgetDataObj.md)
- [New-GCalendarEventObj](New-GCalendarEventObj.md)
- [New-GCalendarEventOrganizerDataObj](New-GCalendarEventOrganizerDataObj.md)
- [New-GCalendarEventReminderObj](New-GCalendarEventReminderObj.md)
- [New-GCalendarEventRemindersDataObj](New-GCalendarEventRemindersDataObj.md)
- [New-GCalendarEventSourceDataObj](New-GCalendarEventSourceDataObj.md)


# <a name="classroom"></a>[Classroom Cmdlets](https://developers.google.com/classroom/)
## Google Classroom is mission control for your classes. As a free service for teachers and students, you can create classes, distribute assignments, send feedback, and see everything in one place.
#### Alias
- [Get-GClassroomAlias](Get-GClassroomAlias.md)
- [New-GClassroomAlias](New-GClassroomAlias.md)
- [Remove-GClassroomAlias](Remove-GClassroomAlias.md)

#### Course
- [Get-GClassroomCourse](Get-GClassroomCourse.md)
- [Set-GClassroomCourse](Set-GClassroomCourse.md)
- [New-GClassroomCourse](New-GClassroomCourse.md)
- [Remove-GClassroomCourse](Remove-GClassroomCourse.md)

#### Invitation
- [Get-GClassroomInvitation](Get-GClassroomInvitation.md)
- [New-GClassroomInvitation](New-GClassroomInvitation.md)
- [Remove-GClassroomInvitation](Remove-GClassroomInvitation.md)
- [Approve-GClassroomInvitation](Approve-GClassroomInvitation.md)

#### Student
- [Get-GClassroomStudent](Get-GClassroomStudent.md)
- [New-GClassroomStudent](New-GClassroomStudent.md)
- [Remove-GClassroomStudent](Remove-GClassroomStudent.md)

#### Teacher
- [Get-GClassroomTeacher](Get-GClassroomTeacher.md)
- [New-GClassroomTeacher](New-GClassroomTeacher.md)
- [Remove-GClassroomTeacher](Remove-GClassroomTeacher.md)

#### User Profile
- [Get-GClassroomUserProfile](Get-GClassroomUserProfile.md)


#### Accessory Cmdlets
- [New-GClassroomCourseAliasObj](New-GClassroomCourseAliasObj.md)
- [New-GClassroomCourseObj](New-GClassroomCourseObj.md)
- [New-GClassroomGlobalPermissionObj](New-GClassroomGlobalPermissionObj.md)
- [New-GClassroomInvitationObj](New-GClassroomInvitationObj.md)
- [New-GClassroomNameObj](New-GClassroomNameObj.md)
- [New-GClassroomStudentObj](New-GClassroomStudentObj.md)
- [New-GClassroomTeacherObj](New-GClassroomTeacherObj.md)
- [New-GClassroomUserProfileObj](New-GClassroomUserProfileObj.md)


# <a name="datatransfer"></a>[Data Transfer Cmdlets](https://developers.google.com/admin-sdk/data-transfer/)
## The Data Transfer API manages the transfer of data from one user to another within a domain. One use case of this transfer is to reallocate application data belonging to a user who has left the organization.
- [Get-GDataTransfer](Get-GDataTransfer.md)
- [Get-GDataTransferApplication](Get-GDataTransferApplication.md)
- [New-GDataTransfer](New-GDataTransfer.md)
- [New-GDataTransferApplicationDataObj](New-GDataTransferApplicationDataObj.md)
- [New-GDataTransferApplicationObj](New-GDataTransferApplicationObj.md)
- [New-GDataTransferApplicationParamObj](New-GDataTransferApplicationParamObj.md)
- [New-GDataTransferDataObj](New-GDataTransferDataObj.md)

# <a name="directory"></a>[Directory Cmdlets](https://developers.google.com/admin-sdk/directory/)
## The Directory API lets you perform administrative operations on users, groups, organization units, and devices in your account.
#### ASP
- [Get-GAAsp](Get-GAAsp.md)
- [Remove-GAAsp](Remove-GAAsp.md)

#### Channel
- [Stop-GAChannel](Stop-GAChannel.md)

#### Calendar
- [Get-GACalendar](Get-GACalendar.md)
- [Set-GACalendar](Set-GACalendar.md)
- [New-GACalendar](New-GACalendar.md)
- [Remove-GACalendar](Remove-GACalendar.md)

#### ChromeOS Device
- [Get-GAChromeosdevice](Get-GAChromeosdevice.md)
- [Set-GAChromeosdevice](Set-GAChromeosdevice.md)

#### Customers
- [Get-GACustomers](Get-GACustomers.md)
- [Set-GACustomers](Set-GACustomers.md)

#### Domain
- [Get-GADomain](Get-GADomain.md)
- [New-GADomain](New-GADomain.md)
- [Remove-GADomain](Remove-GADomain.md)

#### Domain Alias
- [Get-GADomainAlias](Get-GADomainAlias.md)
- [New-GADomainAlias](New-GADomainAlias.md)
- [Remove-GADomainAlias](Remove-GADomainAlias.md)

#### Group
- [Get-GAGroup](Get-GAGroup.md)
- [Set-GAGroup](Set-GAGroup.md)
- [New-GAGroup](New-GAGroup.md)
- [Remove-GAGroup](Remove-GAGroup.md)

#### Group Alias
- [Get-GAGroupAlias](Get-GAGroupAlias.md)
- [New-GAGroupAlias](New-GAGroupAlias.md)
- [Remove-GAGroupAlias](Remove-GAGroupAlias.md)

#### Group Member
- [Get-GAGroupMember](Get-GAGroupMember.md)
- [Set-GAGroupMember](Set-GAGroupMember.md)
- [Add-GAGroupMember](Add-GAGroupMember.md)
- [Remove-GAGroupMember](Remove-GAGroupMember.md)

#### Mobile Device
- [Get-GAMobiledevice](Get-GAMobiledevice.md)
- [Remove-GAMobiledevice](Remove-GAMobiledevice.md)
- [Invoke-GAMobiledevice](Invoke-GAMobiledevice.md)

#### Notification
- [Get-GANotification](Get-GANotification.md)
- [Set-GANotification](Set-GANotification.md)
- [Remove-GANotification](Remove-GANotification.md)

#### Org Unit
- [Get-GAOrgUnit](Get-GAOrgUnit.md)
- [Set-GAOrgUnit](Set-GAOrgUnit.md)
- [New-GAOrgUnit](New-GAOrgUnit.md)
- [Remove-GAOrgUnit](Remove-GAOrgUnit.md)

#### Privilege
- [Get-GAPrivilege](Get-GAPrivilege.md)

#### Role
- [Get-GARole](Get-GARole.md)
- [Set-GARole](Set-GARole.md)
- [New-GARole](New-GARole.md)
- [Remove-GARole](Remove-GARole.md)

#### Role Assignment
- [Get-GARoleAssignment](Get-GARoleAssignment.md)
- [New-GARoleAssignment](New-GARoleAssignment.md)
- [Remove-GARoleAssignment](Remove-GARoleAssignment.md)

#### Schema
- [Get-GASchema](Get-GASchema.md)
- [Set-GASchema](Set-GASchema.md)
- [New-GASchema](New-GASchema.md)
- [Remove-GASchema](Remove-GASchema.md)
- [New-GASchemaField](New-GASchemaField.md) *
- [New-GASchemaFieldCollection](New-GASchemaFieldCollection.md) *

#### Token
- [Get-GAToken](Get-GAToken.md)
- [Remove-GAToken](Remove-GAToken.md)

#### User
- [Get-GAUser](Get-GAUser.md)
- [Set-GAUser](Set-GAUser.md)
- [New-GAUser](New-GAUser.md)
- [Remove-GAUser](Remove-GAUser.md)
- [Restore-GAUser](Restore-GAUser.md)

#### User Alias
- [Get-GAUserAlias](Get-GAUserAlias.md)
- [New-GAUserAlias](New-GAUserAlias.md)
- [Remove-GAUserAlias](Remove-GAUserAlias.md)

#### User Photo
- [Get-GAUserPhoto](Get-GAUserPhoto.md)
- [Set-GAUserPhoto](Set-GAUserPhoto.md)
- [Remove-GAUserPhoto](Remove-GAUserPhoto.md)

#### User Property *
- [Get-GAUserProperty](Get-GAUserProperty.md) *
- [New-GAUserProperty](New-GAUserProperty.md) *
- [Remove-GAUserProperty](Remove-GAUserProperty.md) *
- [New-GAUserPropertyCollection](New-GAUserPropertyCollection.md) *

#### Verification Code
- [Get-GAVerificationCode](Get-GAVerificationCode.md)
- [New-GAVerificationCode](New-GAVerificationCode.md)
- [Revoke-GAVerificationCode](Revoke-GAVerificationCode.md)

#### Accessory Cmdlets
- [New-GAAliasObj](New-GAAliasObj.md)
- [New-GACalendarResourceObj](New-GACalendarResourceObj.md)
- [New-GACustomerObj](New-GACustomerObj.md)
- [New-GACustomerPostalAddressObj](New-GACustomerPostalAddressObj.md)
- [New-GADomainAliasObj](New-GADomainAliasObj.md)
- [New-GADomainsObj](New-GADomainsObj.md)
- [New-GARoleAssignmentObj](New-GARoleAssignmentObj.md)
- [New-GARoleObj](New-GARoleObj.md)
- [New-GASchemaFieldSpecObj](New-GASchemaFieldSpecObj.md)
- [New-GASchemaObj](New-GASchemaObj.md)
- [New-GAUserAddressObj](New-GAUserAddressObj.md)
- [New-GAUserEmailObj](New-GAUserEmailObj.md)
- [New-GAUserExternalIdObj](New-GAUserExternalIdObj.md)
- [New-GAUserImObj](New-GAUserImObj.md)
- [New-GAUserNameObj](New-GAUserNameObj.md)
- [New-GAUserObj](New-GAUserObj.md)
- [New-GAUserOrganizationObj](New-GAUserOrganizationObj.md)
- [New-GAUserPhoneObj](New-GAUserPhoneObj.md)
- [New-GAUserRelationObj](New-GAUserRelationObj.md)
- [New-GAUserWebsiteObj](New-GAUserWebsiteObj.md)

# <a name="discovery"></a>[Discovery Cmdlets](https://developers.google.com/discovery/)
## Programmatically read metadata about Google APIs.
- [Get-GDiscoveryList](Get-GDiscoveryList.md)
- [Get-GDiscoveryRestData](Get-GDiscoveryRestData.md)

# <a name="drive"></a>[Drive Cmdlets](https://developers.google.com/drive/v2/web/about-sdk)
## The Drive platform gives you a group of APIs along with client libraries, language-specific examples, and documentation to help you develop apps that integrate with Drive.

#### Change
- [Get-GDriveChange](Get-GDriveChange.md)
- [Watch-GDriveChange](Watch-GDriveChange.md)

#### Comment
- [Get-GDriveComment](Get-GDriveComment.md)
- [New-GDriveComment](New-GDriveComment.md)
- [Remove-GDriveComment](Remove-GDriveComment.md)
- [Update-GDriveComment](Update-GDriveComment.md)

#### File
- [Get-GDriveFile](Get-GDriveFile.md)
- [New-GDriveFile](New-GDriveFile.md)
- [Copy-GDriveFile](Copy-GDriveFile.md)
- [Export-GDriveFile](Export-GDriveFile.md)
- [Update-GDriveFile](Update-GDriveFile.md)
- [Remove-GDriveFile](Remove-GDriveFile.md)
- [Watch-GDriveFile](Watch-GDriveFile.md)
- [New-GDriveFileId](New-GDriveFileId.md)
- [Clear-GDriveTrash](Clear-GDriveTrash.md)

#### Permissions
- [Get-GDrivePermission](Get-GDrivePermission.md)
- [New-GDrivePermission](New-GDrivePermission.md)
- [Remove-GDrivePermission](Remove-GDrivePermission.md)

#### Reply
- [Get-GDriveReply](Get-GDriveReply.md)
- [New-GDriveReply](New-GDriveReply.md)
- [Remove-GDriveReply](Remove-GDriveReply.md)

#### Revision
- [Get-GDriveRevision](Get-GDriveRevision.md)
- [Remove-GDriveRevision](Remove-GDriveRevision.md)

#### Other Cmdlets
- [Get-GDriveAbout](Get-GDriveAbout.md)
- [Get-GDriveChangeStartPageToken](Get-GDriveChangeStartPageToken.md)
- [Stop-GDriveChannel](Stop-GDriveChannel.md)

#### Accessory Cmdlets
- [New-GDriveCommentObj](New-GDriveCommentObj.md)
- [New-GDriveCommentQuotedFileContentDataObj](New-GDriveCommentQuotedFileContentDataObj.md)
- [New-GDriveContentHintsDataThumbnailDataObj](New-GDriveContentHintsDataThumbnailDataObj.md)
- [New-GDriveFileCapabilitiesDataObj](New-GDriveFileCapabilitiesDataObj.md)
- [New-GDriveFileContentHintsDataObj](New-GDriveFileContentHintsDataObj.md)
- [New-GDriveFileImageMediaMetadataDataObj](New-GDriveFileImageMediaMetadataDataObj.md)
- [New-GDriveFileObj](New-GDriveFileObj.md)
- [New-GDriveFileVideoMediaMetadataDataObj](New-GDriveFileVideoMediaMetadataDataObj.md)
- [New-GDriveImageMediaMetadataDataLocationDataObj](New-GDriveImageMediaMetadataDataLocationDataObj.md)
- [New-GDrivePermissionObj](New-GDrivePermissionObj.md)
- [New-GDriveReplyObj](New-GDriveReplyObj.md)
- [New-GDriveUserObj](New-GDriveUserObj.md)

# <a name="emailsettings"></a>[Email Settings Cmdlets](https://developers.google.com/admin-sdk/email-settings/)
## The Email Settings API enables Google partners to programmatically manipulate most user-level Google Mail settings.
#### Delegation
- [Get-GEmailSettingsDelegation](Get-GEmailSettingsDelegation.md)
- [New-GEmailSettingsDelegation](New-GEmailSettingsDelegation.md)
- [Remove-GEmailSettingsDelegation](Remove-GEmailSettingsDelegation.md)

#### Forwarding
- [Get-GEmailSettingsForwarding](Get-GEmailSettingsForwarding.md)
- [Set-GEmailSettingsForwarding](Set-GEmailSettingsForwarding.md)

#### IMAP Settings
- [Get-GEmailSettingsImap](Get-GEmailSettingsImap.md)
- [Set-GEmailSettingsImap](Set-GEmailSettingsImap.md)

#### Label
- [Get-GEmailSettingsLabel](Get-GEmailSettingsLabel.md)
- [New-GEmailSettingsLabel](New-GEmailSettingsLabel.md)
- [Remove-GEmailSettingsLabel](Remove-GEmailSettingsLabel.md)

#### POP Settings
- [Get-GEmailSettingsPop](Get-GEmailSettingsPop.md)
- [Set-GEmailSettingsPop](Set-GEmailSettingsPop.md)

#### SendAs Alias
- [Get-GEmailSettingsSendasAlias](Get-GEmailSettingsSendasAlias.md)
- [New-GEmailSettingsSendasAlias](New-GEmailSettingsSendasAlias.md)

#### Signature
- [Get-GEmailSettingsSignature](Get-GEmailSettingsSignature.md)
- [Set-GEmailSettingsSignature](Set-GEmailSettingsSignature.md)

#### Vacation Responder
- [Get-GEmailSettingsVacationResponder](Get-GEmailSettingsVacationResponder.md)
- [Set-GEmailSettingsVacationResponder](Set-GEmailSettingsVacationResponder.md)

#### Other Cmdlets
- [New-GEmailSettingsFilter](New-GEmailSettingsFilter.md)
- [Set-GEmailSettingsGeneral](Set-GEmailSettingsGeneral.md)
- [Set-GEmailSettingsLanguage](Set-GEmailSettingsLanguage.md)
- [Set-GEmailSettingsWebClip](Set-GEmailSettingsWebClip.md)

# <a name="gmail"></a>[Gmail Cmdlets](https://developers.google.com/gmail/api/)
## Read and send messages, work with labels, and search for specific threads.
#### Attachment
- [Get-GGmailAttachment](Get-GGmailAttachment.md)

#### Draft
- [Get-GGmailDraft](Get-GGmailDraft.md)
- [Set-GGmailDraft](Set-GGmailDraft.md)
- [New-GGmailDraft](New-GGmailDraft.md)
- [Remove-GGmailDraft](Remove-GGmailDraft.md)
- [Send-GGmailDraft](Send-GGmailDraft.md)

#### History
- [Get-GGmailHistory](Get-GGmailHistory.md)

#### Label
- [Get-GGmailLabel](Get-GGmailLabel.md)
- [Set-GGmailLabel](Set-GGmailLabel.md)
- [New-GGmailLabel](New-GGmailLabel.md)
- [Remove-GGmailLabel](Remove-GGmailLabel.md)

#### Message
- [Get-GGmailMessage](Get-GGmailMessage.md)
- [Set-GGmailMessage](Set-GGmailMessage.md)
- [New-GGmailMessage](New-GGmailMessage.md)
- [Remove-GGmailMessage](Remove-GGmailMessage.md)
- [Import-GGmailMessage](Import-GGmailMessage.md)
- [Send-GGmailMessage](Send-GGmailMessage.md)

#### Profile
- [Get-GGmailProfile](Get-GGmailProfile.md)

#### Thread
- [Get-GGmailThread](Get-GGmailThread.md)
- [Set-GGmailThread](Set-GGmailThread.md)
- [Remove-GGmailThread](Remove-GGmailThread.md)

#### Watch
- [Stop-GGmail](Stop-GGmail.md)
- [Watch-GGmail](Watch-GGmail.md)

#### Accessory Cmdlets
- [New-GGmailMessageObj](New-GGmailMessageObj.md)
- [New-GGmailMessagePartObj](New-GGmailMessagePartObj.md)

# <a name="groupsmigration"></a>[Groups Migration Cmdlets](https://developers.google.com/admin-sdk/groups-migration/v1/get-start/getting-started)
## Migrate emails from public folders and distribution lists to Google Groups discussion archives.
- [New-GGroupsMigration](New-GGroupsMigration.md)

# <a name="groupssettings"></a>[Groups Settings Cmdlets](https://developers.google.com/admin-sdk/groups-settings/get_started)
## Manage internal and external group access, edit group notifications, configure discussion archiving and message moderation, and customize your account's user groups.
- [Get-GGroupssettings](Get-GGroupssettings.md)
- [Set-GGroupssettings](Set-GGroupssettings.md)

#### Accessory Cmdlets
- [New-GGroupssettingsObj](New-GGroupssettingsObj.md)

# <a name="licensing"></a>[Enterprise License Manager Cmdlets](https://developers.google.com/admin-sdk/licensing/v1/get-start/getting-started)
## The Enterprise License Manager API lets you assign, update, retrieve, and delete user licenses.
- [Get-GLicenseAssignment](Get-GLicenseAssignment.md)
- [New-GLicenseAssignment](New-GLicenseAssignment.md)
- [Remove-GLicenseAssignment](Remove-GLicenseAssignment.md)
- [Set-GLicenseAssignment](Set-GLicenseAssignment.md)

# <a name="reports"></a>[Reports Cmdlets](https://developers.google.com/admin-sdk/reports/v1/get-start/getting-started)
## Use the Reports API to gain insights on content management with Google Drive activity reports. Audit administrator actions. Generate customer and user usage reports.
- [Get-GRepActivity](Get-GRepActivity.md)
- [Get-GRepCustomerUsageReport](Get-GRepCustomerUsageReport.md)
- [Get-GRepUserUsageReport](Get-GRepUserUsageReport.md)
- [Stop-GRepChannel](Stop-GRepChannel.md)
- [Watch-GRepActivity](Watch-GRepActivity.md)

#### Accessory Cmdlets
- [New-GReportsChannelObj](New-GReportsChannelObj.md)

# <a name="reseller"></a>[Reseller Cmdlets](https://developers.google.com/admin-sdk/reseller/v1/get-start/getting-started)
## Use the Reseller API to place customer orders and manage Google Apps monthly post-pay subscriptions.
#### Customer
- [Get-GResellerCustomer](Get-GResellerCustomer.md)
- [Set-GResellerCustomer](Set-GResellerCustomer.md)
- [New-GResellerCustomer](New-GResellerCustomer.md)

#### Subscription
- [Get-GResellerSubscription](Get-GResellerSubscription.md)
- [New-GResellerSubscription](New-GResellerSubscription.md)
- [Remove-GResellerSubscription](Remove-GResellerSubscription.md)
- [Enable-GResellerSubscription](Enable-GResellerSubscription.md)
- [Suspend-GResellerSubscription](Suspend-GResellerSubscription.md)

#### Other Cmdlets
- [Set-GResellerSubscriptionPlan](Set-GResellerSubscriptionPlan.md)
- [Set-GResellerSubscriptionRenewal](Set-GResellerSubscriptionRenewal.md)
- [Set-GResellerSubscriptionSeats](Set-GResellerSubscriptionSeats.md)
- [Start-GResellerSubscriptionPaidService](Start-GResellerSubscriptionPaidService.md)

#### Accessory Cmdlets
- [New-GResellerCustomerObj](New-GResellerCustomerObj.md)
- [New-GResellerRenewalSettingsObj](New-GResellerRenewalSettingsObj.md)
- [New-GResellerSeatsObj](New-GResellerSeatsObj.md)
- [New-GResellerSubscriptionObj](New-GResellerSubscriptionObj.md)
- [New-GResellerSubscriptionPlanDataObj](New-GResellerSubscriptionPlanDataObj.md)
- [New-GResellerSubscriptionTransferInfoDataObj](New-GResellerSubscriptionTransferInfoDataObj.md)
- [New-GResellerSubscriptionTrialSettingsDataObj](New-GResellerSubscriptionTrialSettingsDataObj.md)

# <a name="sharedcontacts"></a>[Shared Contacts Cmdlets](https://developers.google.com/admin-sdk/domain-shared-contacts/)
## NOTE: There is only a partial integration with this API. Some features may not work as expected. Use at your own risk and test thoroughly.
## Retrieve and update external contacts that are shared to all users in a Google Apps domain. Access specific photos and contacts with query parameters. Learn how to speed up your app with batch requests.
- [Get-GSharedContact](Get-GSharedContact.md)
- [Set-GSharedContact](Set-GSharedContact.md)
- [New-GSharedContact](New-GSharedContact.md)
- [Remove-GSharedContact](Remove-GSharedContact.md)

#### Accessory Cmdlets
- [New-GSharedContactEmailObj](New-GSharedContactEmailObj.md)
- [New-GSharedContactEntryLinkObj](New-GSharedContactEntryLinkObj.md)
- [New-GSharedContactExtendedPropertyObj](New-GSharedContactExtendedPropertyObj.md)
- [New-GSharedContactImObj](New-GSharedContactImObj.md)
- [New-GSharedContactNameObj](New-GSharedContactNameObj.md)
- [New-GSharedContactOrgObj](New-GSharedContactOrgObj.md)
- [New-GSharedContactPhoneNumberObj](New-GSharedContactPhoneNumberObj.md)
- [New-GSharedContactPostalAddressObj](New-GSharedContactPostalAddressObj.md)
- [New-GSharedContactWhereObj](New-GSharedContactWhereObj.md)
