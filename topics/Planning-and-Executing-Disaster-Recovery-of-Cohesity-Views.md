# Protecting Views for DR

In a scenario where the customer has two Cohesity clusters, one at their primary site and another at their DR site, we can create a protection job to protect a Cohesity view, applying a protection policy that includes replication to the DR cluster. If there are a lot of views to be protected, we can automate the creation of the protection jobs with the following PowerShell scripts:

Protect a view: <https://github.com/bseltz-cohesity/scripts/tree/master/powershell/protectView>
Protect a list of views: <https://github.com/bseltz-cohesity/scripts/tree/master/powershell/protectViewList>

## View Settings

As of this writing, not all view configuration settings are captured during replication. To automate the failover process, we can implement a script to periodically capture the view settings and store them in JSON files at the DR site, and apply them as we failover the views to the DR site. The following scripts are available for this:

ViewDR Scripts: <https://github.com/bseltz-cohesity/scripts/tree/master/powershell/viewDR651>

Also included in those scripts is a script to clone the views at the DR site at time of failover.

## NameSpace Design

For smooth transition of user access during a failover, abstraction of the UNC paths is recommended. Rather than pointing users to \\\\clustername\viewname, we can use a DFS namespace or a DNS CNAME to add a level of abstraction to the path. That way, when we want users to access the views on the DR cluster, we can simply update DFS folder targets or DNS CNAME targets at time of failover.

## Using DFS Folder Targets

For customers that use DFS, they may have an Active Directory-based DFS NameSpace such as \\\\mydomain.net\shares. Within this namespace we can add folders like \\\\mydomain.net\shares\view1 and for that folder we can add referral targets like \\\\cohesitycluster1.mydomain.net\view1 and \\\\cohesitycluster2.mydomain.net\view1, settings the state to Online (enabled) for cluster1, and Offline (disabled) for cluster2. This will mean all users access view1 at the primary site until failover when we can switch the state of the targets. Here are some PowerShell example commands to manage the targets:

```powershell
# add a folder target for the DR site
New-DfsnFolderTarget -Path \\mydomain.net\shares\view1 -TargetPath \\cohesitycluster2.mydomain.net\view1 -State Offline

# disable access to the primary site
Set-DfsnFolderTarget -Path \\mydomain.net\shares\view1 -TargetPath \\cohesitycluster1.mydomain.net\view1 -State Offline

# enable access to the DR site
Set-DfsnFolderTarget -Path \\mydomain.net\shares\view1 -TargetPath \\cohesitycluster2.mydomain.net\view1 -State Online
# end
```

## Using a DNS CNAME

For customers not using DFS, they can create a DNS CNAME that points to the primary Cohesity cluster, like:

```text
cohesitynas CNAME cohesitycluster1.mydomain.net
```

At time of failover, the CNAME can be updated to point to the DR Cohesity cluster using PowerShell commands:

```powershell
# update CNAME to point to DR cluster
$cname = Get-DnsServerResourceRecord -ZoneName mydomain.net -ComputerName mydomain.net -Name cohesitynas
$newcname = $cname.Clone()
$newcname.RecordData.HostNameAlias = 'cohesitycluster2.mydomain.net.'
$null = Set-DnsServerResourceRecord -NewInputObject $newcname -OldInputObject $cname -ZoneName mydomain.net -ComputerName mydomain.net -PassThru
# end
```

## Kerberos Authentication

In customer environments where Kerberos authentication is required, the use of a CNAME will cause authentication failure unless the alternate name is registered in Active Directory, either as a computer account or a ServicePrincipalName. Using a ServicePrincipalName is recommended here because it is easy to move during failover.

Using PowerShell commands, we can query the SPNs on the primary cluster, remove our alternate name from the primary cluster, and add it to the DR cluster:

```powershell
# display SPNs from primary Cohesity cluster
$computerAccount = Get-ADComputer -Identity cohesitycluster1 -Properties ServicePrincipalNames
$computerAccount.ServicePrincipalNames

cifs/cohesitynas.mydomain.net # this is the SPN for our CNAME
HOST/cohesitycluster1.mydomain.net
HOST/cohesitycluster1

# remove the SPN from primary cluster and add it to DR cluster
Set-ADComputer -Identity cohesitycluster1 -ServicePrincipalNames @{Remove='cifs/cohesitynas.mydomain.net'}
Set-ADComputer -Identity cohesitycluster2 -ServicePrincipalNames @{Add='cifs/cohesitynas.mydomain.net'}

# display SPNs on DR cluster
$computerAccount = Get-ADComputer -Identity cohesitycluster2 -Properties ServicePrincipalNames
$computerAccount.ServicePrincipalNames

cifs/cohesitynas.mydomain.net # this is the SPN for our CNAME
HOST/cohesitycluster2.mydomain.net
HOST/cohesitycluster2
# end
```
