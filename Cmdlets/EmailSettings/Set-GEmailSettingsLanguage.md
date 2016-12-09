## Deprectiation Notice: The Email Settings API is deprecated and will be turned off on July 7, 2017. Migrate to the Gmail API as soon as possible to avoid disruptions to your application. See the following URL for more information: https://developers.google.com/admin-sdk/email-settings/

# Set-GEmailSettingsLanguage
## SYNOPSIS
Update the display language setting in Google Mail.

## SYNTAX

### word
```
Set-GEmailSettingsLanguage [-UserName] <String> [-Language] <LanguageLanguageEnum> [-Domain <String>]
 [-GAuthId <String>] [-WhatIf] [-Confirm]
```

### abbrev
```
Set-GEmailSettingsLanguage [-UserName] <String> [-LanguageAbbreviation] <LanguageLanguageAbbrevEnum>
 [-Domain <String>] [-GAuthId <String>] [-WhatIf] [-Confirm]
```

## DESCRIPTION
Update the display language setting in Google Mail.

## EXAMPLES

### ----------  EXAMPLE 1  ----------
```
PS C:\> Get-GEmailSettingsLanguage -UserName $SomeUserNameString -Language $SomeLanguageEnum
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

### ----------  EXAMPLE 2  ----------
```
PS C:\> Get-GEmailSettingsLanguage -UserName $SomeUserNameString -LanguageAbbreviation $SomeLanguageAbbreviationEnum
```

This automatically generated example serves to show the bare minimum required to call this Cmdlet.

Additional examples may be added, viewed and edited by users on the community wiki at the URL found in the related links.

## PARAMETERS

### -UserName
The target Google Apps user.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: True
Position: 0
Default value: 
Accept pipeline input: False
Accept wildcard characters: False
```

### -Language
Google Mail's display language

Possible values: Arabic, Bengali, Bulgarian, Catalan, Chinese_Simplified, Chinese_Traditional, Croatian, Czech, Danish, Dutch, English_United_States, English_United_Kingdom, Estonian, Finnish, French, German, Greek, Gujarati, Hebrew, Hindi, Hungarian, Icelandic, Indonesian, Italian, Japanese, Kannada, Korean, Latvian, Lithuanian, Malay, Malayalam, Marathi, Norwegian, Oriya, Persian, Polish, Portuguese_Brazil, Portuguese_Portugal, Romanian, Russian, Serbian, Slovak, Slovenian, Spanish, Swedish, Tagalog, Tamil, Telugu, Thai, Turkish, Ukrainian, Urdu, Vietnamese

```yaml
Type: LanguageLanguageEnum
Parameter Sets: word
Aliases: 
Accepted values: Arabic, Bengali, Bulgarian, Catalan, Chinese_Simplified, Chinese_Traditional, Croatian, Czech, Danish, Dutch, English_United_States, English_United_Kingdom, Estonian, Finnish, French, German, Greek, Gujarati, Hebrew, Hindi, Hungarian, Icelandic, Indonesian, Italian, Japanese, Kannada, Korean, Latvian, Lithuanian, Malay, Malayalam, Marathi, Norwegian, Oriya, Persian, Polish, Portuguese_Brazil, Portuguese_Portugal, Romanian, Russian, Serbian, Slovak, Slovenian, Spanish, Swedish, Tagalog, Tamil, Telugu, Thai, Turkish, Ukrainian, Urdu, Vietnamese

Required: True
Position: 2
Default value: Arabic
Accept pipeline input: False
Accept wildcard characters: False
```

### -LanguageAbbreviation
Google Mail's display language, abbreviated

Possible values: ar, bn, bg, ca, zh_CN, zh_TW, hr, cs, da, nl, en_US, en_GB, et, fi, fr, de, el, gu, iw, i, hu, is, in, it, ja, kn, ko, lv, lt, ms, l, mr, no, or, fa, pl, pt_BR, pt_PT, ro, ru, sr, sk, sl, es, sv, tl, ta, te, th, tr, uk, ur, vi

```yaml
Type: LanguageLanguageAbbrevEnum
Parameter Sets: abbrev
Aliases: 
Accepted values: ar, bn, bg, ca, zh_CN, zh_TW, hr, cs, da, nl, en_US, en_GB, et, fi, fr, de, el, gu, iw, i, hu, is, in, it, ja, kn, ko, lv, lt, ms, l, mr, no, or, fa, pl, pt_BR, pt_PT, ro, ru, sr, sk, sl, es, sv, tl, ta, te, th, tr, uk, ur, vi

Required: True
Position: 2
Default value: Ar
Accept pipeline input: False
Accept wildcard characters: False
```

### -Domain
The target domain for this email settings cmdlet.

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: Named
Default value: 
Accept pipeline input: True (ByPropertyName)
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
The target domain for this email settings cmdlet.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Email Settings API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Wiki page for this Cmdlet]](https://github.com/squid808/gShell/wiki/Get-GEmailSettingsLanguage)

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

