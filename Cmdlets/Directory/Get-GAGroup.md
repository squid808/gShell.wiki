# Get-GAGroup
## SYNOPSIS
Retrieve Group

## SYNTAX

### OneGroup (Default)
```
Get-GAGroup [-GroupKey] <String> [-StandardQueryParams <StandardQueryParameters>] [-GAuthId <String>] [-WhatIf] [-Confirm]
```

### AllGroups
```
Get-GAGroup [-All] [[-MaxResults] <Int32>] [[-Customer] <String>] [[-Domain] <String>]
 [-StandardQueryParams <StandardQueryParameters>] [-GAuthId <String>] [-WhatIf] [-Confirm]
```

### OneUser
```
Get-GAGroup [[-UserName] <String>] [[-MaxResults] <Int32>] [[-Domain] <string>] [-GAuthId <string>] [-StandardQueryParams <StandardQueryParameters>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Retrieve Group

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Get-GAGroup -Email $SomeGroupNameString
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

### ----------  EXAMPLE 2  ----------
```
PS C:\> Get-GAGroup -All
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

### ----------  EXAMPLE 3  ----------
```
PS C:\> Get-GAGroup -UserName $SomeUserNameString
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -GroupKey
Email or immutable Id of the group

```yaml
Type: String
Parameter Sets: OneGroup
Aliases:

Required: True
Position: 0
Default value:
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -All
A switch to list all results.

```yaml
Type: SwitchParameter
Parameter Sets: AllGroups
Aliases:

Required: True
Position: 1
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -UserName
Email or immutable Id of the user if only those groups are to be listed, the given user is a member of.
If Id, it should match with id of user object

```yaml
Type: String
Parameter Sets: OneUser
Aliases:

Required: False
Position: 2
Default value:
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -MaxResults
Maximum number of results to return.
Default is 200

```yaml
Type: Int32
Parameter Sets: OneUser, AllGroups
Aliases:

Required: False
Position: 3
Default value:
Accept pipeline input: False
Accept wildcard characters: False
```

### -Customer
The unique ID for the customer's Google account.
In case of a multi-domain account, to fetch all groups for a customer, fill this field instead of domain.
As an account administrator, you can also use the my_customer alias to represent your account's customerId.
The customerId is also returned as part of the Users resource.

```yaml
Type: String
Parameter Sets: AllGroups
Aliases:

Required: False
Position: 4
Default value:
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Domain
The domain name.
Use this field to get fields from only one domain.
To return all domains for a customer account, use the customer query parameter instead.

```yaml
Type: String
Parameter Sets: AllGroups
Aliases:

Required: False
Position: 5
Default value:
Accept pipeline input: True (ByPropertyName)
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
Email or immutable Id of the group

### System.String
Email or immutable Id of the user if only those groups are to be listed, the given user is a member of.
If Id, it should match with id of user object

### System.String
The unique ID for the customer's Google account.
In case of a multi-domain account, to fetch all groups for a customer, fill this field instead of domain.
As an account administrator, you can also use the my_customer alias to represent your account's customerId.
The customerId is also returned as part of the Users resource.

### System.String
The domain name.
Use this field to get fields from only one domain.
To return all domains for a customer account, use the customer query parameter instead.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Get-GAGroup)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)
