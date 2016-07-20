#Service Accounts

### What is it?
Most Cmdlets for Google Apps require that you have authenticated as an administrator to that Google Apps domain. However, some other Cmdlets need to work *on behalf of the user* instead. For instance, if you need to do anything with any other user's [[Gmail Messages|Get-GGMailMessage]], you will need a Service Account.

In order to use a Service Account, you will need to take some additional steps beyond what is needed to run the Cmdlets as thepy are.

### Overview
You will need to create a service account in the Google Developer's console. Once you have created that service account, you will have downloaded a key file that you will use with [[Set-GShellServiceAccount]]. After you have done this, you will be able to use any target cmdlet (if it supports service accounts) in the [[Gmail, Drive or Calendar APIs|Cmdlet-Index]] by using the additional parameter *TargetUserEmail*.

## Step By Step
### Step 1 - Create the Service Account
Log in to the Google Developer's Console

### Step 2 - Set-GShellServiceAccount

### Step 3 - Use it
Prior to having a service account set up, you just use the traditional parameters as you would see on the Google API References. For instance to get the first 100 messages in your inbox you might use the following:

```powershell
Get-GGmailMessage -MaxResults 100 -All -UserId me
```

Now that you have set up the service account, you can add the service account parameter, *TargetUserEmail*:

```powershell
Get-GGmailMessage -MaxResults 50 -All -UserId me -TargetUserEmail cburke
```

That's all there is to it! Remember, you only want to use this when you need to use the Gmail, Drive or Calendar APIs to impersonate the user. For other things like any EmailSettings Cmdlets, those already assume you are using them as the admin, so you don't need to do anything else. Plus, the service account parameter isn't available for any incorrect APIs anyways!

######Edited: 2016/07/19
