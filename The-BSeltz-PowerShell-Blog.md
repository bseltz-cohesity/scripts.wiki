# Stay Up to Date

The Cohesity API PowerShell function library (cohesity-api.ps1) is updated periodically. You can always find the latest version here: <https://github.com/bseltz-cohesity/scripts/tree/master/powershell/cohesity-api>

## Topics

* [Authentication Explained](https://github.com/bseltz-cohesity/scripts/wiki/Authentication-Explained)

## What's New in 2021.11.10

Version 2021.11.10 of cohesity-api.ps1 has been published. We added functions to enable context switching: getContext and setContext. Also, since Cohesity is always expanding the list of services we offer, we added support for two new classes of API end-points: DMaaS (Backup as a Service) and Helios Reporting v2.

### Context Switching

Context switching allows you to authenticate to multiple Cohesity clusters, and switch back and forth without having to re-authenticate (which can take a few seconds and generates a new auth token each time). To perform context switching, you authenticate to a Cohesity cluster, store that context in a variable using `getContext`, authenticate to another cluster and store that context, then you can use `setContext` to switch contexts. For example:

```powershell
# authenticate to cluster1
PS ~/scripts/powershell> apiauth cluster1 admin
Connected!

# store the context in a variable
PS ~/scripts/powershell> $cluster1Context = getContext

# authenticate to cluster2
PS ~/scripts/powershell> apiauth cluster2 admin
Connected!

# store the context in a variable
PS ~/scripts/powershell> $cluster2Context = getContext

# switch context to cluster1
PS ~/scripts/powershell> setContext $cluster1Context
PS ~/scripts/powershell> (api get cluster).name
CLUSTER1

# switch context to cluster2
PS ~/scripts/powershell> setContext $cluster2Context
PS ~/scripts/powershell> (api get cluster).name
CLUSTER2
```

### DMaaS Support

We can now write scripts to manage DMaaS. The first of example of this allows you to protect a list of Microsoft 365 user mailboxes: <https://github.com/bseltz-cohesity/scripts/tree/master/powershell/protectDmaasM365Mailboxes>

### Helios Reporting V2

We can now write scripts to generate the new Helios v2 Reports. This first example of this allows you to generate the Storage Consumption per Object report: <https://github.com/bseltz-cohesity/scripts/tree/master/reports/heliosStoragePerObjectReport>

## What's New in 2021.10.14

Version 2021.10.14 of cohesity-api.ps1 (The Cohesity API PowerShell funciton library) has been published. We added functions to store and import a password for a non-interactive user (who can't be prompted to store their own password): storePasswordForUser and importStoredPassword.

### Password Store and Import

Normally, when you want scripts to run unattended, you need to store the API password (or API key) in encrypted storage, and to do that, you log with the Windows (or Linux or Mac) account and simply run a script. You will be prompted for your API password and the password will be stored. Subsequent script runs will silently retrieve the password.

However, you may be running scripts via the Windows Task Scheduler or as part of a SQL Agent job, using a functional service account that does not have the right to logon interactively. In this case, you need to help the user get the password stored. This can be done by having an interactive user store the password using `storePasswordForUser`, and then the non interactive user can run `importStoredPassword` to retrieve and store the password. Like so:

```powershell
# interactive user stores the password
PS ~/scripts/powershell> storePasswordForUser -vip mycluster -username thatuser -domain mydomain.net
Enter password for thatuser at mycluster: ********
Confirm password for thatuser at mycluster: ********

Password stored. Use key 45355232094434 to unlock

# non-interactive user retrieves the password
PS ~/scripts/powershell> importStoredPassword -vip mycluster -username thatuser -domain mydomain.net -key 45355232094434  
Password imported successfully
```
