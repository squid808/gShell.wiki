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
- [[Get-GShellClientSecrets]]
- [[Set-GShellClientSecrets]]
- [[Remove-GShellClientSecrets]]
- [[Get-GShellDomain]]
- [[Set-GShellDomain]]
- [[Remove-GShellDomain]]
- [[Get-GShellUser]]
- [[Remove-GShellUser]]
- [[Set-GShellServiceAccount]]
- [[Set-GShellSettings]]
- [[Invoke-GShellScopeManager]]
- [[New-GShellStandardQueryParametersObj]]

# <a name="adminsettings"></a>[Admin Settings Cmdlets](https://developers.google.com/admin-sdk/admin-settings/)
## The Google Apps Admin Settings API allows administrators of Google Apps domains to retrieve and change the settings of their domains in the form of Google Data API feeds.

## Deprectiation Notice: The Admin Settings API is deprecated and is scheduled to be sunset on August 16, 2017. See the following URL for more information: https://developers.google.com/admin-sdk/admin-settings/
- [[Get-GAdminSettingsAdminSecondaryEmail]]
- [[Get-GAdminSettingsCountryCode]]
- [[Get-GAdminSettingsCreationTime]]
- [[Get-GAdminSettingsCurrentUsers]]
- [[Get-GAdminSettingsCustomerPin]]
- [[Get-GAdminSettingsDefaultLanguage]]
- [[Set-GAdminSettingsDefaultLanguage]]
- [[Get-GAdminSettingsEmailGateway]]
- [[Set-GAdminSettingsEmailGateway]]
- [[Get-GAdminSettingsMaximumUsers]]
- [[Get-GAdminSettingsMxVerificationRecords]]
- [[Set-GAdminSettingsMxVerificationRecords]]
- [[Get-GAdminSettingsOrganizationName]]
- [[Set-GAdminSettingsOrganizationName]]
- [[Get-GAdminSettingsProductVersion]]
- [[Get-GAdminSettingsSsoSettings]]
- [[Set-GAdminSettingsSsoSettings]]
- [[Get-GAdminSettingsSsoSigningKey]]
- [[Set-GAdminSettingsSsoSigningKey]]
- [[Set-GAdminSettingsCustomLogo]]
- [[Set-GAdminSettingsEmailRouting]]

# <a name="calendar"></a>[Calendar Cmdlets](https://developers.google.com/google-apps/calendar/)
## The Calendar API lets you display, create and modify calendar events as well as work with many other calendar-related objects, such as calendars or access controls.

#### Calendar
- [[Get-GCalendar]]
- [[Set-GCalendar]]
- [[New-GCalendar]]
- [[Remove-GCalendar]]
- [[Clear-GCalendar]]

#### ACL
- [[Get-GCalendarAcl]]
- [[Set-GCalendarAcl]]
- [[New-GCalendarAcl]]
- [[Remove-GCalendarAcl]]
- [[Watch-GCalendarAcl]]

#### List
- [[Get-GCalendarList]]
- [[Set-GCalendarList]]
- [[New-GCalendarList]]
- [[Remove-GCalendarList]]
- [[Watch-GCalendarList]]

#### Event
- [[Get-GCalendarEvent]]
- [[Set-GCalendarEvent]]
- [[Update-GCalendarEvent]]
- [[New-GCalendarEvent]]
- [[Remove-GCalendarEvent]]
- [[Add-GCalendarEvent]]
- [[Move-GCalendarEvent]]
- [[Import-GCalendarEvent]]
- [[Watch-GCalendarEvent]]
- [[Get-GCalendarEventInstance]]

#### Other Calendar Cmdlets
- [[Get-GCalendarColor]]
- [[Get-GCalendarFreebusy]]
- [[Get-GCalendarSettings]]
- [[Watch-GCalendarSettings]]
- [[Stop-GCalendarChannel]]

#### Accessory Cmdlets
- [[New-GCalendarAclRuleObj]]
- [[New-GCalendarAclRuleScopeDataObj]]
- [[New-GCalendarListEntryNotificationSettingsDataObj]]
- [[New-GCalendarListEntryObj]]
- [[New-GCalendarNotificationObj]]
- [[New-GCalendarObj]]
- [[New-GCalendarChannelObj]]
- [[New-GCalendarEventAttachmentObj]]
- [[New-GCalendarEventAttendeeObj]]
- [[New-GCalendarEventDateTimeObj]]
- [[New-GCalendarEventExtendedPropertiesDataObj]]
- [[New-GCalendarEventGadgetDataObj]]
- [[New-GCalendarEventObj]]
- [[New-GCalendarEventOrganizerDataObj]]
- [[New-GCalendarEventReminderObj]]
- [[New-GCalendarEventRemindersDataObj]]
- [[New-GCalendarEventSourceDataObj]]


# <a name="classroom"></a>[Classroom Cmdlets](https://developers.google.com/classroom/)
## Google Classroom is mission control for your classes. As a free service for teachers and students, you can create classes, distribute assignments, send feedback, and see everything in one place.
#### Alias
- [[Get-GClassroomAlias]]
- [[New-GClassroomAlias]]
- [[Remove-GClassroomAlias]]

#### Course
- [[Get-GClassroomCourse]]
- [[Set-GClassroomCourse]]
- [[New-GClassroomCourse]]
- [[Remove-GClassroomCourse]]

#### Course Work
- [[Get-GClassroomCourseWork]]
- [[New-GClassroomCourseWork]]

#### Guardian
- [[Get-GClassroomGuardian]]
- [[Remove-GClassroomGuardian]]

#### Guardian Invitation
- [[Get-GClassroomGuardianInvitation]]
- [[New-GClassroomGuardianInvitation]]
- [[Set-GClassroomGuardianInvitation]]

#### Invitation
- [[Get-GClassroomInvitation]]
- [[New-GClassroomInvitation]]
- [[Remove-GClassroomInvitation]]
- [[Approve-GClassroomInvitation]]

#### Student
- [[Get-GClassroomStudent]]
- [[New-GClassroomStudent]]
- [[Remove-GClassroomStudent]]

#### Student Submission
- [[Get-GClassroomStudentSubmission]]
- [[Set-GClassroomStudentSubmission]]
- [[Set-GClassroomStudentSubmissionAttachment]]

#### Teacher
- [[Get-GClassroomTeacher]]
- [[New-GClassroomTeacher]]
- [[Remove-GClassroomTeacher]]

#### User Profile
- [[Get-GClassroomUserProfile]]


#### Accessory Cmdlets
- [[New-GClassroomAssignmentObj]]
- [[New-GClassroomAssignmentSubmissionObj]]
- [[New-GClassroomAttachmentObj]]
- [[New-GClassroomCourseAliasObj]]
- [[New-GClassroomCourseMaterialObj]]
- [[New-GClassroomCourseMaterialSetObj]]
- [[New-GClassroomCourseObj]]
- [[New-GClassroomCourseWorkObj]]
- [[New-GClassroomDateObj]]
- [[New-GClassroomDriveFileObj]]
- [[New-GClassroomDriveFolderObj]]
- [[New-GClassroomFormObj]]
- [[New-GClassroomGlobalPermissionObj]]
- [[New-GClassroomGuardianInvitationObj]]
- [[New-GClassroomGuardianObj]]
- [[New-GClassroomInvitationObj]]
- [[New-GClassroomLinkObj]]
- [[New-GClassroomMaterialObj]]
- [[New-GClassroomMultipleChoiceQuestionObj]]
- [[New-GClassroomMultipleChoiceSubmissionObj]]
- [[New-GClassroomNameObj]]
- [[New-GClassroomSharedDriveFileObj]]
- [[New-GClassroomShortAnswerSubmissionObj]]
- [[New-GClassroomStudentObj]]
- [[New-GClassroomStudentSubmissionObj]]
- [[New-GClassroomTeacherObj]]
- [[New-GClassroomTimeOfDayObj]]
- [[New-GClassroomUserProfileObj]]
- [[New-GClassroomYouTubeVideoObj]]


# <a name="datatransfer"></a>[Data Transfer Cmdlets](https://developers.google.com/admin-sdk/data-transfer/)
## The Data Transfer API manages the transfer of data from one user to another within a domain. One use case of this transfer is to reallocate application data belonging to a user who has left the organization.
- [[Get-GDataTransfer]]
- [[Get-GDataTransferApplication]]
- [[New-GDataTransfer]]
- [[New-GDataTransferApplicationDataObj]]
- [[New-GDataTransferApplicationObj]]
- [[New-GDataTransferApplicationParamObj]]
- [[New-GDataTransferDataObj]]

# <a name="directory"></a>[Directory Cmdlets](https://developers.google.com/admin-sdk/directory/)
## The Directory API lets you perform administrative operations on users, groups, organization units, and devices in your account.
#### Admin
- [[Set-GAUserAdmin]]

#### ASP
- [[Get-GAAsp]]
- [[Remove-GAAsp]]

#### Channel
- [[Stop-GAChannel]]

#### Calendar
- [[Get-GACalendar]]
- [[Set-GACalendar]]
- [[New-GACalendar]]
- [[Remove-GACalendar]]

#### ChromeOS Device
- [[Get-GAChromeosdevice]]
- [[Set-GAChromeosdevice]]
- [[Invoke-GAChromeosdevice]]

#### Customers
- [[Get-GACustomers]]
- [[Set-GACustomers]]

#### Domain
- [[Get-GADomain]]
- [[New-GADomain]]
- [[Remove-GADomain]]

#### Domain Alias
- [[Get-GADomainAlias]]
- [[New-GADomainAlias]]
- [[Remove-GADomainAlias]]

#### Group
- [[Get-GAGroup]]
- [[Set-GAGroup]]
- [[New-GAGroup]]
- [[Remove-GAGroup]]

#### Group Alias
- [[Get-GAGroupAlias]]
- [[New-GAGroupAlias]]
- [[Remove-GAGroupAlias]]

#### Group Member
- [[Get-GAGroupMember]]
- [[Set-GAGroupMember]]
- [[Add-GAGroupMember]]
- [[Remove-GAGroupMember]]

#### Mobile Device
- [[Get-GAMobiledevice]]
- [[Remove-GAMobiledevice]]
- [[Invoke-GAMobiledevice]]

#### Notification
- [[Get-GANotification]]
- [[Set-GANotification]]
- [[Remove-GANotification]]

#### Org Unit
- [[Get-GAOrgUnit]]
- [[Set-GAOrgUnit]]
- [[New-GAOrgUnit]]
- [[Remove-GAOrgUnit]]

#### Privilege
- [[Get-GAPrivilege]]

#### Role
- [[Get-GARole]]
- [[Set-GARole]]
- [[New-GARole]]
- [[Remove-GARole]]

#### Role Assignment
- [[Get-GARoleAssignment]]
- [[New-GARoleAssignment]]
- [[Remove-GARoleAssignment]]

#### Schema
- [[Get-GASchema]]
- [[Set-GASchema]]
- [[New-GASchema]]
- [[Remove-GASchema]]
- [[New-GASchemaField]]
- [[New-GASchemaFieldCollection]]

#### Token
- [[Get-GAToken]]
- [[Remove-GAToken]]

#### User
- [[Get-GAUser]]
- [[Set-GAUser]]
- [[New-GAUser]]
- [[Remove-GAUser]]
- [[Restore-GAUser]]

#### User Alias
- [[Get-GAUserAlias]]
- [[New-GAUserAlias]]
- [[Remove-GAUserAlias]]

#### User Photo
- [[Get-GAUserPhoto]]
- [[Set-GAUserPhoto]]
- [[Remove-GAUserPhoto]]

#### User Property *
- [[Get-GAUserProperty]]
- [[New-GAUserProperty]]
- [[Remove-GAUserProperty]]
- [[New-GAUserPropertyCollection]]

#### Verification Code
- [[Get-GAVerificationCode]]
- [[New-GAVerificationCode]]
- [[Revoke-GAVerificationCode]]

#### Accessory Cmdlets
- [[New-GAAliasObj]]
- [[New-GACalendarResourceObj]]
- [[New-GACustomerObj]]
- [[New-GACustomerPostalAddressObj]]
- [[New-GADomainAliasObj]]
- [[New-GADomainsObj]]
- [[New-GARoleAssignmentObj]]
- [[New-GARoleObj]]
- [[New-GASchemaFieldSpecObj]]
- [[New-GASchemaObj]]
- [[New-GAUserAddressObj]]
- [[New-GAUserEmailObj]]
- [[New-GAUserExternalIdObj]]
- [[New-GAUserImObj]]
- [[New-GAUserNameObj]]
- [[New-GAUserObj]]
- [[New-GAUserOrganizationObj]]
- [[New-GAUserPhoneObj]]
- [[New-GAUserRelationObj]]
- [[New-GAUserWebsiteObj]]

# <a name="discovery"></a>[Discovery Cmdlets](https://developers.google.com/discovery/)
## Programmatically read metadata about Google APIs.
- [[Get-GDiscoveryList]]
- [[Get-GDiscoveryRestData]]

# <a name="drive"></a>[Drive Cmdlets](https://developers.google.com/drive/v2/web/about-sdk)
## The Drive platform gives you a group of APIs along with client libraries, language-specific examples, and documentation to help you develop apps that integrate with Drive.

#### Change
- [[Get-GDriveChange]]
- [[Watch-GDriveChange]]

#### Comment
- [[Get-GDriveComment]]
- [[New-GDriveComment]]
- [[Remove-GDriveComment]]
- [[Update-GDriveComment]]

#### File
- [[Get-GDriveFile]]
- [[New-GDriveFile]]
- [[Copy-GDriveFile]]
- [[Export-GDriveFile]]
- [[Update-GDriveFile]]
- [[Remove-GDriveFile]]
- [[Watch-GDriveFile]]
- [[New-GDriveFileId]]
- [[Clear-GDriveTrash]]

#### Permissions
- [[Get-GDrivePermission]]
- [[New-GDrivePermission]]
- [[Remove-GDrivePermission]]

#### Reply
- [[Get-GDriveReply]]
- [[New-GDriveReply]]
- [[Remove-GDriveReply]]

#### Revision
- [[Get-GDriveRevision]]
- [[Remove-GDriveRevision]]

#### Other Cmdlets
- [[Get-GDriveAbout]]
- [[Get-GDriveChangeStartPageToken]]
- [[Stop-GDriveChannel]]

#### Accessory Cmdlets
- [[New-GDriveCommentObj]]
- [[New-GDriveCommentQuotedFileContentDataObj]]
- [[New-GDriveContentHintsDataThumbnailDataObj]]
- [[New-GDriveFileCapabilitiesDataObj]]
- [[New-GDriveFileContentHintsDataObj]]
- [[New-GDriveFileImageMediaMetadataDataObj]]
- [[New-GDriveFileObj]]
- [[New-GDriveFileVideoMediaMetadataDataObj]]
- [[New-GDriveImageMediaMetadataDataLocationDataObj]]
- [[New-GDrivePermissionObj]]
- [[New-GDriveReplyObj]]
- [[New-GDriveUserObj]]

# <a name="emailsettings"></a>[Email Settings Cmdlets](https://developers.google.com/admin-sdk/email-settings/)
## The Email Settings API enables Google partners to programmatically manipulate most user-level Google Mail settings.
## Deprectiation Notice: The Email Settings API is deprecated and will be turned off on July 7, 2017. Migrate to the Gmail API as soon as possible to avoid disruptions to your application. See the following URL for more information: https://developers.google.com/admin-sdk/email-settings/
#### Delegation
- [[Get-GEmailSettingsDelegation]]
- [[New-GEmailSettingsDelegation]]
- [[Remove-GEmailSettingsDelegation]]

#### Forwarding
- [[Get-GEmailSettingsForwarding]]
- [[Set-GEmailSettingsForwarding]]

#### IMAP Settings
- [[Get-GEmailSettingsImap]]
- [[Set-GEmailSettingsImap]]

#### Label
- [[Get-GEmailSettingsLabel]]
- [[New-GEmailSettingsLabel]]
- [[Remove-GEmailSettingsLabel]]

#### POP Settings
- [[Get-GEmailSettingsPop]]
- [[Set-GEmailSettingsPop]]

#### SendAs Alias
- [[Get-GEmailSettingsSendasAlias]]
- [[New-GEmailSettingsSendasAlias]]

#### Signature
- [[Get-GEmailSettingsSignature]]
- [[Set-GEmailSettingsSignature]]

#### Vacation Responder
- [[Get-GEmailSettingsVacationResponder]]
- [[Set-GEmailSettingsVacationResponder]]

#### Other Cmdlets
- [[New-GEmailSettingsFilter]]
- [[Set-GEmailSettingsGeneral]]
- [[Set-GEmailSettingsLanguage]]
- [[Set-GEmailSettingsWebClip]]

# <a name="gmail"></a>[Gmail Cmdlets](https://developers.google.com/gmail/api/)
## Read and send messages, work with labels, and search for specific threads.
#### Attachment
- [[Get-GGmailAttachment]]

#### Draft
- [[Get-GGmailDraft]]
- [[Set-GGmailDraft]]
- [[New-GGmailDraft]]
- [[Remove-GGmailDraft]]
- [[Send-GGmailDraft]]

#### Filter
- [[Get-GGmailFilter]]
- [[New-GGmailFilter]]
- [[Remove-GGmailFilter]]

#### Forwarding Address
- [[Get-GGmailForwardingAddress]]
- [[New-GGmailForwardingAddress]]
- [[Remove-GGmailForwardingAddress]]

#### History
- [[Get-GGmailHistory]]

#### Label
- [[Get-GGmailLabel]]
- [[Set-GGmailLabel]]
- [[New-GGmailLabel]]
- [[Remove-GGmailLabel]]

#### Message
- [[Get-GGmailMessage]]
- [[Set-GGmailMessage]]
- [[New-GGmailMessage]]
- [[Remove-GGmailMessage]]
- [[Import-GGmailMessage]]
- [[Send-GGmailMessage]]

#### Profile
- [[Get-GGmailProfile]]

#### SendAs
- [[Get-GGmailSendAs]]
- [[New-GGmailSendAs]]
- [[Remove-GGmailSendAs]]
- [[Send-GGmailSendAsVerification]]
- [[Set-GGmailSendAs]]

#### Settings
- [[Get-GGmailSettings]]
- [[Set-GGmailSettings]]

#### Thread
- [[Get-GGmailThread]]
- [[Set-GGmailThread]]
- [[Remove-GGmailThread]]

#### Watch
- [[Stop-GGmail]]
- [[Watch-GGmail]]

#### Accessory Cmdlets
- [[New-GGmailAutoForwardingObj]]
- [[New-GGmailFilterActionObj]]
- [[New-GGmailFilterCriteriaObj]]
- [[New-GGmailFilterObj]]
- [[New-GGmailImapSettingsObj]]
- [[New-GGmailMessageObj]]
- [[New-GGmailMessagePartObj]]
- [[New-GGmailPopSettingsObj]]
- [[New-GGmailSendAsObj]]
- [[New-GGmailSmtpMsaObj]]
- [[New-GGmailVacationSettingsObj]]


# <a name="groupsmigration"></a>[Groups Migration Cmdlets](https://developers.google.com/admin-sdk/groups-migration/v1/get-start/getting-started)
## Migrate emails from public folders and distribution lists to Google Groups discussion archives.
- [[New-GGroupsMigration]]

# <a name="groupssettings"></a>[Groups Settings Cmdlets](https://developers.google.com/admin-sdk/groups-settings/get_started)
## Manage internal and external group access, edit group notifications, configure discussion archiving and message moderation, and customize your account's user groups.
- [[Get-GGroupssettings]]
- [[Set-GGroupssettings]]

#### Accessory Cmdlets
- [[New-GGroupssettingsObj]]

# <a name="licensing"></a>[Enterprise License Manager Cmdlets](https://developers.google.com/admin-sdk/licensing/v1/get-start/getting-started)
## The Enterprise License Manager API lets you assign, update, retrieve, and delete user licenses.
- [[Get-GLicenseAssignment]]
- [[New-GLicenseAssignment]]
- [[Remove-GLicenseAssignment]]
- [[Set-GLicenseAssignment]]

# <a name="reports"></a>[Reports Cmdlets](https://developers.google.com/admin-sdk/reports/v1/get-start/getting-started)
## Use the Reports API to gain insights on content management with Google Drive activity reports. Audit administrator actions. Generate customer and user usage reports.
- [[Get-GRepActivity]]
- [[Get-GRepCustomerUsageReport]]
- [[Get-GRepUserUsageReport]]
- [[Stop-GRepChannel]]
- [[Watch-GRepActivity]]

#### Accessory Cmdlets
- [[New-GReportsChannelObj]]

# <a name="reseller"></a>[Reseller Cmdlets](https://developers.google.com/admin-sdk/reseller/v1/get-start/getting-started)
## Use the Reseller API to place customer orders and manage Google Apps monthly post-pay subscriptions.
#### Customer
- [[Get-GResellerCustomer]]
- [[Set-GResellerCustomer]]
- [[New-GResellerCustomer]]

#### Subscription
- [[Get-GResellerSubscription]]
- [[New-GResellerSubscription]]
- [[Remove-GResellerSubscription]]
- [[Enable-GResellerSubscription]]
- [[Suspend-GResellerSubscription]]

#### Other Cmdlets
- [[Set-GResellerSubscriptionPlan]]
- [[Set-GResellerSubscriptionRenewal]]
- [[Set-GResellerSubscriptionSeats]]
- [[Start-GResellerSubscriptionPaidService]]

#### Accessory Cmdlets
- [[New-GResellerCustomerObj]]
- [[New-GResellerRenewalSettingsObj]]
- [[New-GResellerSeatsObj]]
- [[New-GResellerSubscriptionObj]]
- [[New-GResellerSubscriptionPlanDataObj]]
- [[New-GResellerSubscriptionTransferInfoDataObj]]
- [[New-GResellerSubscriptionTrialSettingsDataObj]]

# <a name="sharedcontacts"></a>[Shared Contacts Cmdlets](https://developers.google.com/admin-sdk/domain-shared-contacts/)
## NOTE: There is only a partial integration with this API. Some features may not work as expected. Use at your own risk and test thoroughly.
## Retrieve and update external contacts that are shared to all users in a Google Apps domain. Access specific photos and contacts with query parameters. Learn how to speed up your app with batch requests.
- [[Get-GSharedContact]]
- [[Set-GSharedContact]]
- [[New-GSharedContact]]
- [[Remove-GSharedContact]]

#### Accessory Cmdlets
- [[New-GSharedContactEmailObj]]
- [[New-GSharedContactEntryLinkObj]]
- [[New-GSharedContactExtendedPropertyObj]]
- [[New-GSharedContactImObj]]
- [[New-GSharedContactNameObj]]
- [[New-GSharedContactOrgObj]]
- [[New-GSharedContactPhoneNumberObj]]
- [[New-GSharedContactPostalAddressObj]]
- [[New-GSharedContactWhereObj]]
