# Remove-GAUserProperty
## SYNOPSIS

## SYNTAX

### ClearOneProperty
```
Remove-GAUserProperty [-GShellObject <GShellUserObject>] [[-PropertyType] <GAUserPropertyType>]
 [[-Index] <Int32>] [-Force] [[-UserName] <String>] [-Domain <String>] [-WhatIf] [-Confirm]
```

### ClearOneType
```
Remove-GAUserProperty [-GShellObject <GShellUserObject>] [[-PropertyType] <GAUserPropertyType>] [-ClearType]
 [-Force] [[-UserName] <String>] [-Domain <String>] [-WhatIf] [-Confirm]
```

### ClearAll
```
Remove-GAUserProperty [-GShellObject <GShellUserObject>] [-ClearAll] [-Force] [[-UserName] <String>]
 [-Domain <String>] [-WhatIf] [-Confirm]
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
Position: Named
Default value: 
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -PropertyType
Possible values: address, email, externalid, im, organization, phone, relation

```yaml
Type: GAUserPropertyType
Parameter Sets: ClearOneProperty, ClearOneType
Aliases: Type
Accepted values: address, email, externalid, im, organization, phone, relation

Required: False
Position: 3
Default value: Address
Accept pipeline input: False
Accept wildcard characters: False
```

### -Index
The 0-based index number of the item you want to remove for the given Property Type.
(The first item in the list is an index of 0.)

```yaml
Type: Int32
Parameter Sets: ClearOneProperty
Aliases: 

Required: False
Position: 4
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -ClearType
Clear the entire selected property type for the given user.

```yaml
Type: SwitchParameter
Parameter Sets: ClearOneType
Aliases: 

Required: False
Position: 5
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -ClearAll
Clear all property types for the given user.

```yaml
Type: SwitchParameter
Parameter Sets: ClearAll
Aliases: 

Required: False
Position: 6
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Force
Force the action to complete without a prompt to continue.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: 

Required: False
Position: 7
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

