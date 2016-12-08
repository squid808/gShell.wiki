# Watch-GDriveChange
## SYNOPSIS
Subscribes to changes for a user.

## SYNTAX

```
Watch-GDriveChange [-PageToken] <String> [[-ChannelBody] <Channel>] [[-IncludeRemoved] <Boolean>]
 [[-PageSize] <Int32>] [[-RestrictToMyDrive] <Boolean>] [[-Spaces] <String>] [-TargetUserEmail <String>]
 [-Domain <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Subscribes to changes for a user.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Watch-GDriveChange -PageToken $SomePageTokenString -ChannelBody $SomeChannelObj
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -PageToken
The token for continuing a previous list request on the next page.
This should be set to the value of 'nextPageToken' from the previous response or to the response from the getStartPageToken method.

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

### -ChannelBody
An notification channel used to watch for resource changes.

```yaml
Type: Channel
Parameter Sets: (All)
Aliases: 

Required: False
Position: 1
Default value: 
Accept pipeline input: True (ByPropertyName, ByValue)
Accept wildcard characters: False
```

### -IncludeRemoved
Whether to include changes indicating that items have left the view of the changes list, for example by deletion or lost access.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases: 

Required: False
Position: 2
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -PageSize
The maximum number of changes to return per page.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases: 

Required: False
Position: 3
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -RestrictToMyDrive
Whether to restrict the results to changes inside the My Drive hierarchy.
This omits changes to files such as those in the Application Data folder or shared files which have not been added to My Drive.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases: 

Required: False
Position: 4
Default value: 
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Spaces
A comma-separated list of spaces to query within the user corpus.
Supported values are 'drive', 'appDataFolder' and 'photos'.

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

### -TargetUserEmail
The email account to be targeted by the service account.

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
The token for continuing a previous list request on the next page.
This should be set to the value of 'nextPageToken' from the previous response or to the response from the getStartPageToken method.

### Google.Apis.Drive.v3.Data.Channel
An notification channel used to watch for resource changes.

### System.Boolean
Whether to include changes indicating that items have left the view of the changes list, for example by deletion or lost access.

### System.Int32
The maximum number of changes to return per page.

### System.Boolean
Whether to restrict the results to changes inside the My Drive hierarchy.
This omits changes to files such as those in the Application Data folder or shared files which have not been added to My Drive.

### System.String
A comma-separated list of spaces to query within the user corpus.
Supported values are 'drive', 'appDataFolder' and 'photos'.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Drive API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Watch-GDriveChange)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

