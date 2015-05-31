#New-GAUserProperty

##Summary
Create a new GAUserProperty object in Powershell. Does not make changes on the server.

##Syntax
The Syntax for each Property Type is different. See below for details.
```powershell
New-GAUserProperty [[-PropertyType] <GAUserPropertyType> {address | email
    | externalid | im | organization | phone | relation}] [-Type]
    <GAUserAddressType> {custom | home | work | other} [[-CustomType]
    <string>] [[-SourceIsStructured] <bool>] [[-Formatted] <string>] [[-PoBox]
    <string>] [[-ExtendedAddress] <string>] [[-StreetAddress] <string>]
    [[-Locality] <string>] [[-Region] <string>] [[-PostalCode] <string>]
    [[-Country] <string>] [[-Primary] <bool>] [[-CountryCode] <string>]
    [-WhatIf] [-Confirm]  [<CommonParameters>]
```

##Detailed Description
New-GAUserProperty creates a [[UserProperty object|GAUserProperty]] specific to the type identified in the Cmdlet. It is important to identify the -PropertyType parameter as the first parameter if you are using the IntelliSense for auto-completion, otherwise you will see the default set of parameters for the *address* type only. See [[Working-With-User-Properties|Working-With-User-Properties]] for more information.

Aside from the ```-PropertyType``` property that is standard for all seven types, the remaining properties will change depending on which ```-PropertyType``` you select. The syntax and parameters for each are grouped in to the seven possible types below.

##General Parameters

#####*PropertyType*
The extended property type to create. Possible options are: address, email, externalid, im, organization, phone, and relation.

---
##Parameter Sets
- [Address](#address)
- [Email](#email)
- [ExternalId](#externalid)
- [Im](#im)
- [Organization](#organization)
- [Phone](#phone)
- [Relation](#relation)


##Address
```powershell
New-GAUserProperty [[-PropertyType] <GAUserPropertyType>] [-WhatIf [<SwitchParameter>]] [-Confirm [<SwitchParameter>]] [-Type] <GAUserAddressType> [[-CustomType] <String>] [[-SourceIsStructured] <Nullable`1[Boolean]>] [[-Formatted] <String>] [[-PoBox] <String>] [[-ExtendedAddress] <String>] [[-StreetAddress] <String>] [[-Locality] <String>] [[-Region] <String>] [[-PostalCode] <String>] [[-Country] <String>] [[-Primary] <Nullable`1[Boolean]>] [[-CountryCode] <String>] [<CommonParameters>]
```

#####*Type*
The address type. Allowed values are: custom, home, other, work

#####*CustomType*
If the address type is custom, this property contains the custom value.

#####*SourceIsStructured*
Indicates if the user-supplied address was formatted. Formatted addresses are not currently supported.

#####*Formatted*
A full and unstructured postal address.

#####*PoBox*
The post office box, if present.

#####*ExtendedAddress*
For extended addresses, such as an address that includes a sub-region.

#####*StreetAddress*
The street address, such as 1600 Amphitheatre Parkway. Whitespace within the string is ignored; however, newlines are significant.

#####*Locality*
The town or city of the address.

#####*Region*
The abbreviated province or state.

#####*PostalCode*
The ZIP or postal code, if applicable.

#####*Country*
Country.

#####*Primary*
If this is the user's primary address. The addresses list may contain only one primary address.

#####*CountryCode*
The country code. Uses the ISO 3166-1 standard.

---

##Email
```powershell
New-GAUserProperty [[-PropertyType] <GAUserPropertyType>] [-WhatIf [<SwitchParameter>]] [-Confirm [<SwitchParameter>]] [[-Address] <String>] [[-CustomType] <String>] [[-Primary] <Boolean>] [[-Type] <GAUserEmailType>] [<CommonParameters>]
```

#####*Address*
The user's email address. Also serves as the email ID. This value can be the user's primary email address or an alias.

#####*CustomType*
If the value of type is custom, this property contains the custom type string.

#####*Primary*
Idicates if this is the user's primary email. Only one entry can be marked as primary.

#####*Type*
The type of the email account. Valid values are: custom, home, other, work

---

##ExternalId
```powershell
New-GAUserProperty [[-PropertyType] <GAUserPropertyType>] [-WhatIf [<SwitchParameter>]] [-Confirm [<SwitchParameter>]] [[-CustomType] <String>] [[-Type] <GAUserExternalIdType>] [[-Value] <String>] [<CommonParameters>]
```

#####*CustomType*
If the external ID type is custom, this property holds the custom type.

#####*Type*
The type of the ID. Allowed values are: account, custom, customer, network, organization"

#####*Value*
The value of the ID.

---

##Im
```powershell
New-GAUserProperty [[-PropertyType] <GAUserPropertyType>] [-WhatIf [<SwitchParameter>]] [-Confirm [<SwitchParameter>]] [[-CustomProtocol] <String>] [[-CustomType] <String>] [[-Im] <String>] [[-Primary] <Boolean>] [[-Protocol] <GAUserImProtocol>] [[-Type] <GAUserIMType>] [<CommonParameters>]
```

#####*CustomProtocol*
If the protocol value is custom_protocol, this property holds the custom protocol's string.

#####*CustomType*
If the IM type is custom, this property holds the custom type string.

#####*Im*
The user's IM network ID.

#####*Primary*
If this is the user's primary IM. Only one entry in the IM list can have a value of true.

#####*Protocol*
An IM protocol identifies the IM network. The value can be a custom network or the standard network. The values are: custom_protocol: A custom IM network protocol, aim: AOL Instant Messenger protocol, gtalk: Google Talk protocol, icq: ICQ protocol, jabber: Jabber protocol, msn: MSN Messenger protocol, net_meeting: Net Meeting protocol, qq: QQ protocol, skype: Skype protocol, yahoo: Yahoo Messenger protocol

#####*Type*
The type must be one of these values: custom, home, other, work

---

##Organization
```powershell
New-GAUserProperty [[-PropertyType] <GAUserPropertyType>] [-WhatIf [<SwitchParameter>]] [-Confirm [<SwitchParameter>]] [[-CostCenter] <String>] [[-CustomType] <String>] [[-Department] <String>] [[-Description] <String>] [[-Domain] <String>] [[-Location] <String>] [[-Name] <String>] [[-Primary] <Boolean>] [[-Symbol] <String>] [[-Title] <String>] [[-Type] <GAUserOrganizationType>] [<CommonParameters>]
```

#####*CostCenter*
The cost center of the user's organization.

#####*CustomType*
If the value of type is custom, this property contains the custom type.

#####*Department*
Specifies the department within the organization, such as 'sales' or 'engineering'.

#####*Description*
The description of the organization.

#####*Domain*
The domain the organization belongs to.

#####*Location*
The physical location of the organization. This does not need to be a fully qualified address.

#####*Name*
The name of the organization.

#####*Primary*
Indicates if this is the user's primary organization. A user may only have one primary organization.

#####*Symbol*
Text string symbol of the organization. For example, the text symbol for Google is GOOG.

#####*Title*
The user's title within the organization, for example 'member' or 'engineer'.

#####*Type*
The type of organization. Possible values are: unknown, school, work, domain_only, custom

---

##Phone
```powershell
New-GAUserProperty [[-PropertyType] <GAUserPropertyType>] [-WhatIf [<SwitchParameter>]] [-Confirm [<SwitchParameter>]] [[-Value] <String>] [[-Primary] <Boolean>] [[-Type] <GAUserPhoneType>] [[-CustomType] <String>] [<CommonParameters>]
```

#####*Value*
A human-readable phone number. It may be in any telephone number format.

#####*Primary*
Indicates if this is the user's primary phone number. A user may only have one primary phone number.

#####*GAUserPhoneType*
The type of phone number. Allowed values are: custom, home, work, other, home_fax, work_fax, mobile, pager, other_fax, compain_main, assistant, car, radio, isdn, callback, telex, tty_tdd, work_mobile, work_pager, main, grand_central

#####*CustomType*
If the value of type is custom, this property contains the custom type.

---

##Relation
```powershell
New-GAUserProperty [[-PropertyType] <GAUserPropertyType>] [-WhatIf [<SwitchParameter>]] [-Confirm [<SwitchParameter>]] [[-CustomType] <String>] [[-Type] <GAUserRelationType>] [[-Value] <String>] [<CommonParameters>]
```

#####*CustomType*
If the value of type is custom, this property contains the custom type.

#####*Type*
The type of relation. Possible values are: custom, spouse, child, mother, father, parent, brother, sister, friend, relative, domestic_partner, manager, assistant, referred_by, partner

#####*Value*
The name of the person the user is related to.

####Other Parameters
Seriously? You want more parameters? <None>

##Examples

####-------------------------- EXAMPLE 1 --------------------------
Command Prompt: *C:\PS>*
```powershell

```

#####Description


#####Output

##See Also
