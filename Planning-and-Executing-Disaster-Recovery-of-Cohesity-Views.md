## Protecting Views for DR

In a scenario where the customer has two Cohesity clusters, one at their primary site and another at their DR site, we can create a protection job to protect a Cohesity view, applying a protection policy that includes replication to the DR cluster. If there are a lot of views to be protected, we can automate the creation of the protection jobs with the following PowerShell scripts:

Protect a view: <https://github.com/bseltz-cohesity/scripts/tree/master/powershell/protectView>
Protect a list of views: <https://github.com/bseltz-cohesity/scripts/tree/master/powershell/protectViewList>





