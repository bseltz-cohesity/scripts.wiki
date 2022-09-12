# Stay Up to Date

The Cohesity API PowerShell function library (cohesity-api.ps1) is updated periodically. You can always find the latest version here: <https://github.com/bseltz-cohesity/scripts/tree/master/powershell/cohesity-api>

## Topics

* [Authentication Explained](https://github.com/bseltz-cohesity/scripts/wiki/Authentication-Explained)

## What's New in 2022.09.11

Version 2022.09.11 has been published.

* API log was updated to rotate at 1MB and include call stack info.
* apiauth: password can be updated or stored by simply using the -password parameter
* apiauth: boolean versions of various parameters were added to simplify varied scenarios. Comprehensive authentication that covers all scenarios including HElios/MCM, DMaaS, Multi-Tenancy API Keys, MFA, etc. can be accomplished like so:

```powershell
# process commandline arguments
[CmdletBinding()]
param (
    [Parameter()][string]$vip='helios.cohesity.com',
    [Parameter()][string]$username = 'helios',
    [Parameter()][string]$domain = 'local',
    [Parameter()][string]$tenant,
    [Parameter()][switch]$useApiKey,
    [Parameter()][string]$password,
    [Parameter()][switch]$noPrompt,
    [Parameter()][switch]$mcm,
    [Parameter()][string]$mfaCode,
    [Parameter()][switch]$emailMfaCode,
    [Parameter()][string]$clusterName,
    [Parameter()][string]$region
)

# source the cohesity-api helper code
. $(Join-Path -Path $PSScriptRoot -ChildPath cohesity-api.ps1)

# authenticate
apiauth -vip $vip -username $username -domain $domain -passwd $password -apiKeyAuthentication $useApiKey -mfaCode $mfaCode -sendMfaCode $emailMfaCode -heliosAuthentication $mcm -regionid $region -tenant $tenant -noPromptForPassword $noPrompt

# select helios/mcm managed cluster
if($USING_HELIOS -and !$region){
    if($clusterName){
        $thisCluster = heliosCluster $clusterName
    }else{
        write-host "Please provide -clusterName when connecting through helios" -ForegroundColor Yellow
        exit 1
    }
}

if(!$cohesity_api.authorized){
    Write-Host "Not authenticated"
    exit 1
}
```

## What's New in 2021.12.07

Version 2021.12.07 of cohesity-api has been published. Support for multifactor authentication has been added.

### Using Totp MFA

```powershell
PS ~/scripts/powershell> apiauth -vip mycluster -username myuser -mfaCode 057476
Connected!
```

### Using Email MFA

```powershell
PS ~/scripts/powershell> apiauth -vip mycluster -username myuser -emailMfaCode  
Enter emailed MFA code: 433192
Connected!
```

## What's New in 2021.11.15

Version 2021.11.15 of cohesity-api.ps1 has been published. New features include:

* functions to enable context switching: getContext and setContext
* Support for DMaaS
* Support for Helios Reporting v2
* Support for Helios On Prem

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

### Connecting to Helios On Prem

You can connect to Helios On Prem like so:

```powershell
PS ~/scripts/powershell> apiauth -vip myhelios.mydomain.net -username myusername@mydomain.net -helios
Connected!
PS ~/scripts/powershell> heliosClusters | ft

       clusterId clusterIncarnationId name         connectedToCluster softwareVersion
       --------- -------------------- ----         ------------------ ---------------
8320511809561830        1632942845742 Cluster1                    True 6.6.0c_release-20210822_0d731348
5809570586764528        1634059524255 Cluster2                    True 6.6.0c_release-20210822_0d731348
3080339450414551        1599661444780 Cluster3                    True 6.6.0c_release-20210822_0d731348

PS ~/scripts/powershell> heliosCluster Cluster1   
```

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
