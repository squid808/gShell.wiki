# Get-GAUserProperty
## SYNOPSIS

## SYNTAX

### OneType
```
Get-GAUserProperty [[-GShellObject] <GShellUserObject>] [-PropertyType] <GAUserPropertyType>
 [[-UserName] <String>] [-Domain <String>] [-WhatIf] [-Confirm]
```

### AllTypes
```
Get-GAUserProperty [[-GShellObject] <GShellUserObject>] [-AllTypes] [[-UserName] <String>] [-Domain <String>]
 [-WhatIf] [-Confirm]
```

## DESCRIPTION
{{Fill in the Description}}

## EXAMPLES

### Example 1
```
PS C:\>  {{ Add example code here }}
```

{{ Add example description here }}

## PARAMETERS

### -GShellObject
The GShellUserObject to act upon.
For example, the result of Get-GAUser

```yaml
Type: GShellUserObject
Parameter Sets: (All)
Aliases: 

Required: False
Position: 2
Default value: 
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -PropertyType
Possible values: address, email, externalid, im, organization, phone, relation

```yaml
Type: GAUserPropertyType
Parameter Sets: OneType
Aliases: Type
Accepted values: address, email, externalid, im, organization, phone, relation

Required: True
Position: 3
Default value: Address
Accept pipeline input: False
Accept wildcard characters: False
```

### -AllTypes
Get all property types for the given user as a Property Collection.

```yaml
Type: SwitchParameter
Parameter Sets: AllTypes
Aliases: 

Required: True
Position: 3
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -UserName
Help Text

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

### gShell.Cmdlets.Directory.GShellUserObject

### System.String

## OUTPUTS

## NOTES

## RELATED LINKS

