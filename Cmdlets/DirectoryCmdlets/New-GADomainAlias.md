# New-GADomainAlias
## SYNOPSIS
Inserts a Domain alias of the customer.

## SYNTAX

```
New-GADomainAlias [-Customer] <String> [[-DomainAliasBody] <DomainAlias>] [-Domain <String>] [-WhatIf]
 [-Confirm]
```

## DESCRIPTION
Inserts a Domain alias of the customer.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> New-GADomainAlias -Customer $SomeCustomerString -DomainAliasBody $SomeDomainAliasObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -Customer
Immutable id of the Google Apps account.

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

### -DomainAliasBody
JSON template for Domain Alias object in Directory API.

```yaml
Type: DomainAlias
Parameter Sets: (All)
Aliases: 

Required: False
Position: 1
Default value: 
Accept pipeline input: True (ByPropertyName, ByValue)
Accept wildcard characters: False
```

### -Domain
The domain against which this cmdlet should run.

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

### System.String
Immutable id of the Google Apps account.

### Google.Apis.admin.Directory.directory_v1.Data.DomainAlias
JSON template for Domain Alias object in Directory API.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/New-GADomainAlias)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

