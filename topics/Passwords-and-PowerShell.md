# Managing Passwords and API Keys in PowerShell

When running the PowerShell scripts in this repository, there are several options to enter and store the password or API key, which offer flexibility to cover different needs.

The original intention of the author was to **NEVER** include a password parameter in any of the scripts, thus avoiding the need to enter the password in clear text on the command line, and also to avoid storing passwords in clear text (in a wrapper script or scheduled task, for example). Instead, the user would be prompted for the password the first time, and the password would be stored in secure storage for later use. The user can then run scripts unattended without having to re-enter the password.

This "secure password storage" is located in the following locations depending on th local operating system:

* On Windows: passwords/API Keys are stored as entries in the currently logged on user's registry, under HKCU:\Software\Cohesity-API. The password is encrypted using Windows secure string encryption
* On Non-Windows: passwords/API Keys are stored as files in currently logged on user's home directory, in a hidden folder (much like ssh keys)

In some cases (as is the case with some Windows service accounts) it may not be possible to log on as that user in order to get a password stored. Therefore, there is are several options on how to get a password stored, with or without the ability to log onto the account.

Let's take the example where you want to run scripts within a SQL Agent job. In this case, when the script runs, the currently logged on user will be the SQL Agent Service Account.

To get a password stored, atarting with the recommended and most secure methods:

## Log on to Windows Interactively as the SQL Agent Service Account (Secure)

Remote Desktop into the SQL Server using the SQL Agent service account. Open Powershell and run any of the PowerShell scripts in this repository, providing a VIP, USERNAME, and DOMAIN. You will be prompted for a password which will be stored in the user's registry as an encrypted secure string.

However, in some cases, the service account is restricted from logging on interactively. In this case, try:

## Log on to Windows Interactively as a Different Privileged User (Secure)

Remote Desktop into the SQL Server using an alternative admin account. Right click the Windows PowerShell icon and "Run as a Different User", and specify the SQL Agent service account. Once PowerShell opens, run any script to get prompted and store the password.

If restrictions block the ability to run PowerShell as the service account:

## Use the Store and Import Method (Secure)

Remote Desktop into the SQL Server using an alternative admin account and open PowerShell. Download this script into the folder where you will be running scripts:

<https://github.com/bseltz-cohesity/scripts/tree/master/powershell/storeAndImportPassword>

To store a password or API Key:

```powershell
./storeAndImportPassword.ps1 -vip mycluster `
                             -username myusername `
                             -domain mydomain.net
```

You will be prompted for the password to store. The output will display a key that will be used later to import the password. The password is stored encrypted and can be decrypted using the key during import.

To import a password:

```powershell
./storeAndImportPassword.ps1 -vip mycluster `
                             -username myusername `
                             -domain mydomain.net `
                             -import `
                             -key somekey
```

To import an API Key:

```powershell
./storeAndImportPassword.ps1 -vip mycluster `
                             -username myusername `
                             -domain mydomain.net `
                             -import `
                             -key somekey `
                             -useApiKey
```

Use the key generated in step 1. This will decrypt the password and import it into user password storage.

This import command can be temporarily added as the first step in the SQL Agent Job, to import the password (which again will be stored in the service account's registry). After the import is run once, the step should be removed.

## Using a Shared Password File (Less Secure)

When it's not possible or not desired to get the password stored in the user's registry, the password can be stored, in a shared password file in the scripts folder. The password is not encrypted, only obfuscated, so this is less secure than previous methods, and relies on the permissions of the scripts folder to restrict access. Download this script:

<https://github.com/bseltz-cohesity/scripts/tree/master/powershell/storePasswordInFile>

Then run the script to store the password:

```powershell
./storePasswordInFile.ps1 -vip mycluster -username myusername -domain mydomain.net -password swordfish
```

## Enter the Password on the Command Line (Not Secure)

Over time, some customers demanded the ability to enter the password in clear text on the command line (which for the life of me I can not understand), so some scripts now do have a password parameter.
