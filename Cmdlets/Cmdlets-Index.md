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
- [Get-GShellClientSecrets](Get-GShellClientSecrets)
- [Set-GShellClientSecrets](Set-GShellClientSecrets)
- [Remove-GShellClientSecrets](Remove-GShellClientSecrets)
- [Get-GShellDomain](Get-GShellDomain)
- [Set-GShellDomain](Set-GShellDomain)
- [Remove-GShellDomain](Remove-GShellDomain)
- [Get-GShellUser](Get-GShellUser)
- [Remove-GShellUser](Remove-GShellUser)
- [Set-GShellServiceAccount](Set-GShellServiceAccount)
- [Set-GShellSettings](Set-GShellSettings)
- [Invoke-ScopeManager](Invoke-ScopeManager)

# <a name="adminsettings"></a>[Admin Settings Cmdlets](https://developers.google.com/admin-sdk/admin-settings/)
## The Google Apps Admin Settings API allows administrators of Google Apps domains to retrieve and change the settings of their domains in the form of Google Data API feeds.
- [Get-GAdminSettingsAdminSecondaryEmail](Get-GAdminSettingsAdminSecondaryEmail)
- [Get-GAdminSettingsCountryCode](Get-GAdminSettingsCountryCode)
- [Get-GAdminSettingsCreationTime](Get-GAdminSettingsCreationTime)
- [Get-GAdminSettingsCurrentUsers](Get-GAdminSettingsCurrentUsers)
- [Get-GAdminSettingsCustomerPin](Get-GAdminSettingsCustomerPin)
- [Get-GAdminSettingsDefaultLanguage](Get-GAdminSettingsDefaultLanguage)
- [Set-GAdminSettingsDefaultLanguage](Set-GAdminSettingsDefaultLanguage)
- [Get-GAdminSettingsEmailGateway](Get-GAdminSettingsEmailGateway)
- [Set-GAdminSettingsEmailGateway](Set-GAdminSettingsEmailGateway)
- [Get-GAdminSettingsMaximumUsers](Get-GAdminSettingsMaximumUsers)
- [Get-GAdminSettingsMxVerificationRecords](Get-GAdminSettingsMxVerificationRecords)
- [Set-GAdminSettingsMxVerificationRecords](Set-GAdminSettingsMxVerificationRecords)
- [Get-GAdminSettingsOrganizationName](Get-GAdminSettingsOrganizationName)
- [Set-GAdminSettingsOrganizationName](Set-GAdminSettingsOrganizationName)
- [Get-GAdminSettingsProductVersion](Get-GAdminSettingsProductVersion)
- [Get-GAdminSettingsSsoSettings](Get-GAdminSettingsSsoSettings)
- [Set-GAdminSettingsSsoSettings](Set-GAdminSettingsSsoSettings)
- [Get-GAdminSettingsSsoSigningKey](Get-GAdminSettingsSsoSigningKey)
- [Set-GAdminSettingsSsoSigningKey](Set-GAdminSettingsSsoSigningKey)
- [Set-GAdminSettingsCustomLogo](Set-GAdminSettingsCustomLogo)
- [Set-GAdminSettingsEmailRouting](Set-GAdminSettingsEmailRouting)

# <a name="calendar"></a>[Calendar Cmdlets](https://developers.google.com/google-apps/calendar/)
## The Calendar API lets you display, create and modify calendar events as well as work with many other calendar-related objects, such as calendars or access controls.

#### Calendar
- [Get-GCalendar](Get-GCalendar)
- [Set-GCalendar](Set-GCalendar)
- [New-GCalendar](New-GCalendar)
- [Remove-GCalendar](Remove-GCalendar)
- [Clear-GCalendar](Clear-GCalendar)

#### ACL
- [Get-GCalendarAcl](Get-GCalendarAcl)
- [Set-GCalendarAcl](Set-GCalendarAcl)
- [New-GCalendarAcl](New-GCalendarAcl)
- [Remove-GCalendarAcl](Remove-GCalendarAcl)
- [Watch-GCalendarAcl](Watch-GCalendarAcl)

#### List
- [Get-GCalendarList](Get-GCalendarList)
- [Set-GCalendarList](Set-GCalendarList)
- [New-GCalendarList](New-GCalendarList)
- [Remove-GCalendarList](Remove-GCalendarList)
- [Watch-GCalendarList](Watch-GCalendarList)

#### Event
- [Get-GCalendarEvent](Get-GCalendarEvent)
- [Set-GCalendarEvent](Set-GCalendarEvent)
- [Update-GCalendarEvent](Update-GCalendarEvent)
- [New-GCalendarEvent](New-GCalendarEvent)
- [Remove-GCalendarEvent](Remove-GCalendarEvent)
- [Add-GCalendarEvent](Add-GCalendarEvent)
- [Move-GCalendarEvent](Move-GCalendarEvent)
- [Import-GCalendarEvent](Import-GCalendarEvent)
- [Watch-GCalendarEvent](Watch-GCalendarEvent)
- [Get-GCalendarEventInstance](Get-GCalendarEventInstance)

#### Other Calendar Cmdlets
- [Get-GCalendarColor](Get-GCalendarColor)
- [Get-GCalendarFreebusy](Get-GCalendarFreebusy)
- [Get-GCalendarSettings](Get-GCalendarSettings)
- [Watch-GCalendarSettings](Watch-GCalendarSettings)
- [Stop-GCalendarChannel](Stop-GCalendarChannel)

#### Accessory Cmdlets
- [New-GCalendarAclRuleObj](New-GCalendarAclRuleObj)
- [New-GCalendarAclRuleScopeDataObj](New-GCalendarAclRuleScopeDataObj)
- [New-GCalendarListEntryNotificationSettingsDataObj](New-GCalendarListEntryNotificationSettingsDataObj)
- [New-GCalendarListEntryObj](New-GCalendarListEntryObj)
- [New-GCalendarNotificationObj](New-GCalendarNotificationObj)
- [New-GCalendarObj](New-GCalendarObj)
- [New-GCalendarChannelObj](New-GCalendarChannelObj)
- [New-GCalendarEventAttachmentObj](New-GCalendarEventAttachmentObj)
- [New-GCalendarEventAttendeeObj](New-GCalendarEventAttendeeObj)
- [New-GCalendarEventDateTimeObj](New-GCalendarEventDateTimeObj)
- [New-GCalendarEventExtendedPropertiesDataObj](New-GCalendarEventExtendedPropertiesDataObj)
- [New-GCalendarEventGadgetDataObj](New-GCalendarEventGadgetDataObj)
- [New-GCalendarEventObj](New-GCalendarEventObj)
- [New-GCalendarEventOrganizerDataObj](New-GCalendarEventOrganizerDataObj)
- [New-GCalendarEventReminderObj](New-GCalendarEventReminderObj)
- [New-GCalendarEventRemindersDataObj](New-GCalendarEventRemindersDataObj)
- [New-GCalendarEventSourceDataObj](New-GCalendarEventSourceDataObj)


# <a name="classroom"></a>[Classroom Cmdlets](https://developers.google.com/classroom/)
## Google Classroom is mission control for your classes. As a free service for teachers and students, you can create classes, distribute assignments, send feedback, and see everything in one place.
#### Alias
- [Get-GClassroomAlias](Get-GClassroomAlias)
- [New-GClassroomAlias](New-GClassroomAlias)
- [Remove-GClassroomAlias](Remove-GClassroomAlias)

#### Course
- [Get-GClassroomCourse](Get-GClassroomCourse)
- [Set-GClassroomCourse](Set-GClassroomCourse)
- [New-GClassroomCourse](New-GClassroomCourse)
- [Remove-GClassroomCourse](Remove-GClassroomCourse)

#### Invitation
- [Get-GClassroomInvitation](Get-GClassroomInvitation)
- [New-GClassroomInvitation](New-GClassroomInvitation)
- [Remove-GClassroomInvitation](Remove-GClassroomInvitation)
- [Approve-GClassroomInvitation](Approve-GClassroomInvitation)

#### Student
- [Get-GClassroomStudent](Get-GClassroomStudent)
- [New-GClassroomStudent](New-GClassroomStudent)
- [Remove-GClassroomStudent](Remove-GClassroomStudent)

#### Teacher
- [Get-GClassroomTeacher](Get-GClassroomTeacher)
- [New-GClassroomTeacher](New-GClassroomTeacher)
- [Remove-GClassroomTeacher](Remove-GClassroomTeacher)

#### User Profile
- [Get-GClassroomUserProfile](Get-GClassroomUserProfile)


#### Accessory Cmdlets
- [New-GClassroomCourseAliasObj](New-GClassroomCourseAliasObj)
- [New-GClassroomCourseObj](New-GClassroomCourseObj)
- [New-GClassroomGlobalPermissionObj](New-GClassroomGlobalPermissionObj)
- [New-GClassroomInvitationObj](New-GClassroomInvitationObj)
- [New-GClassroomNameObj](New-GClassroomNameObj)
- [New-GClassroomStudentObj](New-GClassroomStudentObj)
- [New-GClassroomTeacherObj](New-GClassroomTeacherObj)
- [New-GClassroomUserProfileObj](New-GClassroomUserProfileObj)


# <a name="datatransfer"></a>[Data Transfer Cmdlets](https://developers.google.com/admin-sdk/data-transfer/)
## The Data Transfer API manages the transfer of data from one user to another within a domain. One use case of this transfer is to reallocate application data belonging to a user who has left the organization.
- [Get-GDataTransfer](Get-GDataTransfer)
- [Get-GDataTransferApplication](Get-GDataTransferApplication)
- [New-GDataTransfer](New-GDataTransfer)
- [New-GDataTransferApplicationDataObj](New-GDataTransferApplicationDataObj)
- [New-GDataTransferApplicationObj](New-GDataTransferApplicationObj)
- [New-GDataTransferApplicationParamObj](New-GDataTransferApplicationParamObj)
- [New-GDataTransferDataObj](New-GDataTransferDataObj)

# <a name="directory"></a>[Directory Cmdlets](https://developers.google.com/admin-sdk/directory/)
## The Directory API lets you perform administrative operations on users, groups, organization units, and devices in your account.
#### ASP
- [Get-GAAsp](Get-GAAsp)
- [Remove-GAAsp](Remove-GAAsp)

#### Channel
- [Stop-GAChannel](Stop-GAChannel)

#### Calendar
- [Get-GACalendar](Get-GACalendar)
- [Set-GACalendar](Set-GACalendar)
- [New-GACalendar](New-GACalendar)
- [Remove-GACalendar](Remove-GACalendar)

#### ChromeOS Device
- [Get-GAChromeosdevice](Get-GAChromeosdevice)
- [Set-GAChromeosdevice](Set-GAChromeosdevice)

#### Customers
- [Get-GACustomers](Get-GACustomers)
- [Set-GACustomers](Set-GACustomers)

#### Domain
- [Get-GADomain](Get-GADomain)
- [New-GADomain](New-GADomain)
- [Remove-GADomain](Remove-GADomain)

#### Domain Alias
- [Get-GADomainAlias](Get-GADomainAlias)
- [New-GADomainAlias](New-GADomainAlias)
- [Remove-GADomainAlias](Remove-GADomainAlias)

#### Group
- [Get-GAGroup](Get-GAGroup)
- [Set-GAGroup](Set-GAGroup)
- [New-GAGroup](New-GAGroup)
- [Remove-GAGroup](Remove-GAGroup)

#### Group Alias
- [Get-GAGroupAlias](Get-GAGroupAlias)
- [New-GAGroupAlias](New-GAGroupAlias)
- [Remove-GAGroupAlias](Remove-GAGroupAlias)

#### Group Member
- [Get-GAGroupMember](Get-GAGroupMember)
- [Set-GAGroupMember](Set-GAGroupMember)
- [Add-GAGroupMember](Add-GAGroupMember)
- [Remove-GAGroupMember](Remove-GAGroupMember)

#### Mobile Device
- [Get-GAMobiledevice](Get-GAMobiledevice)
- [Remove-GAMobiledevice](Remove-GAMobiledevice)
- [Invoke-GAMobiledevice](Invoke-GAMobiledevice)

#### Notification
- [Get-GANotification](Get-GANotification)
- [Set-GANotification](Set-GANotification)
- [Remove-GANotification](Remove-GANotification)

#### Org Unit
- [Get-GAOrgUnit](Get-GAOrgUnit)
- [Set-GAOrgUnit](Set-GAOrgUnit)
- [New-GAOrgUnit](New-GAOrgUnit)
- [Remove-GAOrgUnit](Remove-GAOrgUnit)

#### Privilege
- [Get-GAPrivilege](Get-GAPrivilege)

#### Role
- [Get-GARole](Get-GARole)
- [Set-GARole](Set-GARole)
- [New-GARole](New-GARole)
- [Remove-GARole](Remove-GARole)

#### Role Assignment
- [Get-GARoleAssignment](Get-GARoleAssignment)
- [New-GARoleAssignment](New-GARoleAssignment)
- [Remove-GARoleAssignment](Remove-GARoleAssignment)

#### Schema
- [Get-GASchema](Get-GASchema)
- [Set-GASchema](Set-GASchema)
- [New-GASchema](New-GASchema)
- [Remove-GASchema](Remove-GASchema)
- [New-GASchemaField](New-GASchemaField) *
- [New-GASchemaFieldCollection](New-GASchemaFieldCollection) *

#### Token
- [Get-GAToken](Get-GAToken)
- [Remove-GAToken](Remove-GAToken)

#### User
- [Get-GAUser](Get-GAUser)
- [Set-GAUser](Set-GAUser)
- [New-GAUser](New-GAUser)
- [Remove-GAUser](Remove-GAUser)
- [Restore-GAUser](Restore-GAUser)

#### User Alias
- [Get-GAUserAlias](Get-GAUserAlias)
- [New-GAUserAlias](New-GAUserAlias)
- [Remove-GAUserAlias](Remove-GAUserAlias)

#### User Photo
- [Get-GAUserPhoto](Get-GAUserPhoto)
- [Set-GAUserPhoto](Set-GAUserPhoto)
- [Remove-GAUserPhoto](Remove-GAUserPhoto)

#### User Property *
- [Get-GAUserProperty](Get-GAUserProperty) *
- [New-GAUserProperty](New-GAUserProperty) *
- [Remove-GAUserProperty](Remove-GAUserProperty) *
- [New-GAUserPropertyCollection](New-GAUserPropertyCollection) *

#### Verification Code
- [Get-GAVerificationCode](Get-GAVerificationCode)
- [New-GAVerificationCode](New-GAVerificationCode)
- [Revoke-GAVerificationCode](Revoke-GAVerificationCode)

#### Accessory Cmdlets
- [New-GAAliasObj](New-GAAliasObj)
- [New-GACalendarResourceObj](New-GACalendarResourceObj)
- [New-GACustomerObj](New-GACustomerObj)
- [New-GACustomerPostalAddressObj](New-GACustomerPostalAddressObj)
- [New-GADomainAliasObj](New-GADomainAliasObj)
- [New-GADomainsObj](New-GADomainsObj)
- [New-GARoleAssignmentObj](New-GARoleAssignmentObj)
- [New-GARoleObj](New-GARoleObj)
- [New-GASchemaFieldSpecObj](New-GASchemaFieldSpecObj)
- [New-GASchemaObj](New-GASchemaObj)
- [New-GAUserAddressObj](New-GAUserAddressObj)
- [New-GAUserEmailObj](New-GAUserEmailObj)
- [New-GAUserExternalIdObj](New-GAUserExternalIdObj)
- [New-GAUserImObj](New-GAUserImObj)
- [New-GAUserNameObj](New-GAUserNameObj)
- [New-GAUserObj](New-GAUserObj)
- [New-GAUserOrganizationObj](New-GAUserOrganizationObj)
- [New-GAUserPhoneObj](New-GAUserPhoneObj)
- [New-GAUserRelationObj](New-GAUserRelationObj)
- [New-GAUserWebsiteObj](New-GAUserWebsiteObj)

# <a name="discovery"></a>[Discovery Cmdlets](https://developers.google.com/discovery/)
## Programmatically read metadata about Google APIs.
- [Get-GDiscoveryList](Get-GDiscoveryList)
- [Get-GDiscoveryRestData](Get-GDiscoveryRestData)

# <a name="drive"></a>[Drive Cmdlets](https://developers.google.com/drive/v2/web/about-sdk)
## The Drive platform gives you a group of APIs along with client libraries, language-specific examples, and documentation to help you develop apps that integrate with Drive.

#### Change
- [Get-GDriveChange](Get-GDriveChange)
- [Watch-GDriveChange](Watch-GDriveChange)

#### Comment
- [Get-GDriveComment](Get-GDriveComment)
- [New-GDriveComment](New-GDriveComment)
- [Remove-GDriveComment](Remove-GDriveComment)
- [Update-GDriveComment](Update-GDriveComment)

#### File
- [Get-GDriveFile](Get-GDriveFile)
- [New-GDriveFile](New-GDriveFile)
- [Copy-GDriveFile](Copy-GDriveFile)
- [Export-GDriveFile](Export-GDriveFile)
- [Update-GDriveFile](Update-GDriveFile)
- [Remove-GDriveFile](Remove-GDriveFile)
- [Watch-GDriveFile](Watch-GDriveFile)
- [New-GDriveFileId](New-GDriveFileId)
- [Clear-GDriveTrash](Clear-GDriveTrash)

#### Permissions
- [Get-GDrivePermission](Get-GDrivePermission)
- [New-GDrivePermission](New-GDrivePermission)
- [Remove-GDrivePermission](Remove-GDrivePermission)

#### Reply
- [Get-GDriveReply](Get-GDriveReply)
- [New-GDriveReply](New-GDriveReply)
- [Remove-GDriveReply](Remove-GDriveReply)

#### Revision
- [Get-GDriveRevision](Get-GDriveRevision)
- [Remove-GDriveRevision](Remove-GDriveRevision)

#### Other Cmdlets
- [Get-GDriveAbout](Get-GDriveAbout)
- [Get-GDriveChangeStartPageToken](Get-GDriveChangeStartPageToken)
- [Stop-GDriveChannel](Stop-GDriveChannel)

#### Accessory Cmdlets
- [New-GDriveCommentObj](New-GDriveCommentObj)
- [New-GDriveCommentQuotedFileContentDataObj](New-GDriveCommentQuotedFileContentDataObj)
- [New-GDriveContentHintsDataThumbnailDataObj](New-GDriveContentHintsDataThumbnailDataObj)
- [New-GDriveFileCapabilitiesDataObj](New-GDriveFileCapabilitiesDataObj)
- [New-GDriveFileContentHintsDataObj](New-GDriveFileContentHintsDataObj)
- [New-GDriveFileImageMediaMetadataDataObj](New-GDriveFileImageMediaMetadataDataObj)
- [New-GDriveFileObj](New-GDriveFileObj)
- [New-GDriveFileVideoMediaMetadataDataObj](New-GDriveFileVideoMediaMetadataDataObj)
- [New-GDriveImageMediaMetadataDataLocationDataObj](New-GDriveImageMediaMetadataDataLocationDataObj)
- [New-GDrivePermissionObj](New-GDrivePermissionObj)
- [New-GDriveReplyObj](New-GDriveReplyObj)
- [New-GDriveUserObj](New-GDriveUserObj)

# <a name="emailsettings"></a>[Email Settings Cmdlets](https://developers.google.com/admin-sdk/email-settings/)
## The Email Settings API enables Google partners to programmatically manipulate most user-level Google Mail settings.
#### Delegation
- [Get-GEmailSettingsDelegation](Get-GEmailSettingsDelegation)
- [New-GEmailSettingsDelegation](New-GEmailSettingsDelegation)
- [Remove-GEmailSettingsDelegation](Remove-GEmailSettingsDelegation)

#### Forwarding
- [Get-GEmailSettingsForwarding](Get-GEmailSettingsForwarding)
- [Set-GEmailSettingsForwarding](Set-GEmailSettingsForwarding)

#### IMAP Settings
- [Get-GEmailSettingsImap](Get-GEmailSettingsImap)
- [Set-GEmailSettingsImap](Set-GEmailSettingsImap)

#### Label
- [Get-GEmailSettingsLabel](Get-GEmailSettingsLabel)
- [New-GEmailSettingsLabel](New-GEmailSettingsLabel)
- [Remove-GEmailSettingsLabel](Remove-GEmailSettingsLabel)

#### POP Settings
- [Get-GEmailSettingsPop](Get-GEmailSettingsPop)
- [Set-GEmailSettingsPop](Set-GEmailSettingsPop)

#### SendAs Alias
- [Get-GEmailSettingsSendasAlias](Get-GEmailSettingsSendasAlias)
- [New-GEmailSettingsSendasAlias](New-GEmailSettingsSendasAlias)

#### Signature
- [Get-GEmailSettingsSignature](Get-GEmailSettingsSignature)
- [Set-GEmailSettingsSignature](Set-GEmailSettingsSignature)

#### Vacation Responder
- [Get-GEmailSettingsVacationResponder](Get-GEmailSettingsVacationResponder)
- [Set-GEmailSettingsVacationResponder](Set-GEmailSettingsVacationResponder)

#### Other Cmdlets
- [New-GEmailSettingsFilter](New-GEmailSettingsFilter)
- [Set-GEmailSettingsGeneral](Set-GEmailSettingsGeneral)
- [Set-GEmailSettingsLanguage](Set-GEmailSettingsLanguage)
- [Set-GEmailSettingsWebClip](Set-GEmailSettingsWebClip)

# <a name="gmail"></a>[Gmail Cmdlets](https://developers.google.com/gmail/api/)
## Read and send messages, work with labels, and search for specific threads.
#### Attachment
- [Get-GGmailAttachment](Get-GGmailAttachment)

#### Draft
- [Get-GGmailDraft](Get-GGmailDraft)
- [Set-GGmailDraft](Set-GGmailDraft)
- [New-GGmailDraft](New-GGmailDraft)
- [Remove-GGmailDraft](Remove-GGmailDraft)
- [Send-GGmailDraft](Send-GGmailDraft)

#### History
- [Get-GGmailHistory](Get-GGmailHistory)

#### Label
- [Get-GGmailLabel](Get-GGmailLabel)
- [Set-GGmailLabel](Set-GGmailLabel)
- [New-GGmailLabel](New-GGmailLabel)
- [Remove-GGmailLabel](Remove-GGmailLabel)

#### Message
- [Get-GGmailMessage](Get-GGmailMessage)
- [Set-GGmailMessage](Set-GGmailMessage)
- [New-GGmailMessage](New-GGmailMessage)
- [Remove-GGmailMessage](Remove-GGmailMessage)
- [Import-GGmailMessage](Import-GGmailMessage)
- [Send-GGmailMessage](Send-GGmailMessage)

#### Profile
- [Get-GGmailProfile](Get-GGmailProfile)

#### Thread
- [Get-GGmailThread](Get-GGmailThread)
- [Set-GGmailThread](Set-GGmailThread)
- [Remove-GGmailThread](Remove-GGmailThread)

#### Watch
- [Stop-GGmail](Stop-GGmail)
- [Watch-GGmail](Watch-GGmail)

#### Accessory Cmdlets
- [New-GGmailMessageObj](New-GGmailMessageObj)
- [New-GGmailMessagePartObj](New-GGmailMessagePartObj)

# <a name="groupsmigration"></a>[Groups Migration Cmdlets](https://developers.google.com/admin-sdk/groups-migration/v1/get-start/getting-started)
## Migrate emails from public folders and distribution lists to Google Groups discussion archives.
- [New-GGroupsMigration](New-GGroupsMigration)

# <a name="groupssettings"></a>[Groups Settings Cmdlets](https://developers.google.com/admin-sdk/groups-settings/get_started)
## Manage internal and external group access, edit group notifications, configure discussion archiving and message moderation, and customize your account's user groups.
- [Get-GGroupssettings](Get-GGroupssettings)
- [Set-GGroupssettings](Set-GGroupssettings)

#### Accessory Cmdlets
- [New-GGroupssettingsObj](New-GGroupssettingsObj)

# <a name="licensing"></a>[Enterprise License Manager Cmdlets](https://developers.google.com/admin-sdk/licensing/v1/get-start/getting-started)
## The Enterprise License Manager API lets you assign, update, retrieve, and delete user licenses.
- [Get-GLicenseAssignment](Get-GLicenseAssignment)
- [New-GLicenseAssignment](New-GLicenseAssignment)
- [Remove-GLicenseAssignment](Remove-GLicenseAssignment)
- [Set-GLicenseAssignment](Set-GLicenseAssignment)

# <a name="reports"></a>[Reports Cmdlets](https://developers.google.com/admin-sdk/reports/v1/get-start/getting-started)
## Use the Reports API to gain insights on content management with Google Drive activity reports. Audit administrator actions. Generate customer and user usage reports.
- [Get-GRepActivity](Get-GRepActivity)
- [Get-GRepCustomerUsageReport](Get-GRepCustomerUsageReport)
- [Get-GRepUserUsageReport](Get-GRepUserUsageReport)
- [Stop-GRepChannel](Stop-GRepChannel)
- [Watch-GRepActivity](Watch-GRepActivity)

#### Accessory Cmdlets
- [New-GReportsChannelObj](New-GReportsChannelObj)

# <a name="reseller"></a>[Reseller Cmdlets](https://developers.google.com/admin-sdk/reseller/v1/get-start/getting-started)
## Use the Reseller API to place customer orders and manage Google Apps monthly post-pay subscriptions.
#### Customer
- [Get-GResellerCustomer](Get-GResellerCustomer)
- [Set-GResellerCustomer](Set-GResellerCustomer)
- [New-GResellerCustomer](New-GResellerCustomer)

#### Subscription
- [Get-GResellerSubscription](Get-GResellerSubscription)
- [New-GResellerSubscription](New-GResellerSubscription)
- [Remove-GResellerSubscription](Remove-GResellerSubscription)
- [Enable-GResellerSubscription](Enable-GResellerSubscription)
- [Suspend-GResellerSubscription](Suspend-GResellerSubscription)

#### Other Cmdlets
- [Set-GResellerSubscriptionPlan](Set-GResellerSubscriptionPlan)
- [Set-GResellerSubscriptionRenewal](Set-GResellerSubscriptionRenewal)
- [Set-GResellerSubscriptionSeats](Set-GResellerSubscriptionSeats)
- [Start-GResellerSubscriptionPaidService](Start-GResellerSubscriptionPaidService)

#### Accessory Cmdlets
- [New-GResellerCustomerObj](New-GResellerCustomerObj)
- [New-GResellerRenewalSettingsObj](New-GResellerRenewalSettingsObj)
- [New-GResellerSeatsObj](New-GResellerSeatsObj)
- [New-GResellerSubscriptionObj](New-GResellerSubscriptionObj)
- [New-GResellerSubscriptionPlanDataObj](New-GResellerSubscriptionPlanDataObj)
- [New-GResellerSubscriptionTransferInfoDataObj](New-GResellerSubscriptionTransferInfoDataObj)
- [New-GResellerSubscriptionTrialSettingsDataObj](New-GResellerSubscriptionTrialSettingsDataObj)

# <a name="sharedcontacts"></a>[Shared Contacts Cmdlets](https://developers.google.com/admin-sdk/domain-shared-contacts/)
## NOTE: There is only a partial integration with this API. Some features may not work as expected. Use at your own risk and test thoroughly.
## Retrieve and update external contacts that are shared to all users in a Google Apps domain. Access specific photos and contacts with query parameters. Learn how to speed up your app with batch requests.
- [Get-GSharedContact](Get-GSharedContact)
- [Set-GSharedContact](Set-GSharedContact)
- [New-GSharedContact](New-GSharedContact)
- [Remove-GSharedContact](Remove-GSharedContact)

#### Accessory Cmdlets
- [New-GSharedContactEmailObj](New-GSharedContactEmailObj)
- [New-GSharedContactEntryLinkObj](New-GSharedContactEntryLinkObj)
- [New-GSharedContactExtendedPropertyObj](New-GSharedContactExtendedPropertyObj)
- [New-GSharedContactImObj](New-GSharedContactImObj)
- [New-GSharedContactNameObj](New-GSharedContactNameObj)
- [New-GSharedContactOrgObj](New-GSharedContactOrgObj)
- [New-GSharedContactPhoneNumberObj](New-GSharedContactPhoneNumberObj)
- [New-GSharedContactPostalAddressObj](New-GSharedContactPostalAddressObj)
- [New-GSharedContactWhereObj](New-GSharedContactWhereObj)