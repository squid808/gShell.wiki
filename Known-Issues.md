#Known Issues you may want to know about

###Issue with Multidomain support
There is currently a reported issue with Multidomain support where it doesn't work. At all.

###Issue with Multidomain parameter showing up where it doesn't belong.
There is currently an issue where the Multidomain parameter is showing up in cmdlets where it doesn't belong, like Get-GAUserProperty.

###Issue with Get-GAUserProperty not requiring either a UserName or a GShellUserObject
If you don't supply a UserName or GShellUserObject when using Get-GAUserProperty the wrong kind of error will be thrown.

###Issue preventing the full removal of all GAUserProperties of a certain type.
When using Remove-GAUserProperty, it is currently impossible completely clean out an extended property type. This is due to a bug in the underlying API that prevents null values from being processed despite the null values being needed to delete the property. For more information, see the link in the warning of [[Remove-GAUserProperty|Remove-GAUserProperty]].

###Issue with Get-GAOrgUnit preventing you from getting the root orgunit without the ID.
This is due to the underlying .Net API not accepting a blank string, a single "/". Furthermore the API does not return the ID that would be used to get the root, as you can do in the Try it now section of the [API reference](https://developers.google.com/admin-sdk/directory/v1/reference/orgunits/list). You can workaround this by using that webpage to get the ID of the parent directory and using that as the ```-OrgUnitPath``` parameter.

###Issue with Get-GDiscoveryRestData where json references are broken.
This is due to the uderlying .Net API's use of the newtonsoft serializer and deserializer. Basically, Google uses json in a way that the json library they use doesn't like, and things break. I got around this by making a custom serializer that just removes the references.


#Have you found a New Issue?
Please head over to the [Issues Page](https://github.com/squid808/gShell/issues) and let me know!

###Note:
If your issue is not something that can be fixed by me changing some code or if you have any questions, please consider reaching out to me or the community in the [[Discussion Groups|Discussion-Groups]].
