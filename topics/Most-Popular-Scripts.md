# Most Popular Scripts

These are some of the most widely used scripts in this repository. Tried and tested across many customers.

## Backup Now

* [PowerShell Version](https://github.com/bseltz-cohesity/scripts/tree/master/powershell/backupNow)
* [Python Version](https://github.com/bseltz-cohesity/scripts/tree/master/python/backupNow)

This is by far the most widely used script by all kinds of customers who want to automate the starting of backups. It's especially common for database workloads like MSSQL, Oracle, Sybase and DB2, although it can be used to start any type of backup.

## Restore Files

* [PowerShell Version](https://github.com/bseltz-cohesity/scripts/tree/master/powershell/restoreFiles)
* [Python Version](https://github.com/bseltz-cohesity/scripts/tree/master/python/restoreFiles)

Many large customers use physical file-based backups, especially for physical application/database servers where they prefer to use a dump-and-sweep method to backup native database dumps. This script lets you restore those files back to the server. Of course this can be used for typical file level recovery workflows as well.

## Backed Up File List

* [PowerShell Version](https://github.com/bseltz-cohesity/scripts/tree/master/powershell/backedUpFileList)
* [Python Version](https://github.com/bseltz-cohesity/scripts/tree/master/python/backedUpFileList)

This script displays the list of files that are available for restore from previous backups. This is typically used in convert with backupNow and restoreFiles when the workflow is automated and querying the list of backed up files is part of that workflow, either to confirm that certain files have been backed up or available for restore.

## Restore SQL

* [Single DB PowerShell Version](https://github.com/bseltz-cohesity/scripts/tree/master/sql/restoreSQL)
* [Multi DB PowerShell Version](https://github.com/bseltz-cohesity/scripts/tree/master/sql/restoreSQLDBs)

Many SQL DBAs use this script to automate restores of SQL databases for various reasons including refresh of lower environments (test, dev, UAT, etc.) or to enable self-service recovery without using the Cohesity UI.

## Restore Oracle

* [PowerShell Version](https://github.com/bseltz-cohesity/scripts/tree/master/oracle/powershell/restoreOracle)
* [Python Version](https://github.com/bseltz-cohesity/scripts/tree/master/oracle/python/restoreOracle)

Many Oracle DBAs use this script to automate restores of Oracle databases for various reasons including refresh of lower environments (test, dev, UAT, etc.) or to enable self-service recovery without using the Cohesity UI.

## Onboarding Scripts

These scripts are popular when transitioning backups en masse onto Cohesity

* [Register Physical Protection Source (PowerShell)](https://github.com/bseltz-cohesity/scripts/tree/master/powershell/registerPhysical) This script registers a physical protection source
* [Register Phyisical Protection Source (Python)](https://github.com/bseltz-cohesity/scripts/tree/master/python/registerPhysical) This script registers a physical protection source
* [Register Generic NAS Sources (PowerShell)](https://github.com/bseltz-cohesity/scripts/tree/master/powershell/registerGenericNasList) This script registers a list of generic NAS mount points
* [Register Generic NAS Sources (Python)](https://github.com/bseltz-cohesity/scripts/tree/master/python/registerGenericNas) This script registers a list of generic NAS mount points
* [Protect Windows Servers (PowerShell)](https://github.com/bseltz-cohesity/scripts/tree/master/powershell/protectWindows) This script adds Windows servers to a file-based physical protection group
* [Protect Linux Servers (Python)](https://github.com/bseltz-cohesity/scripts/tree/master/python/protectLinux) This script adds non-Windows servers to a file-based physical protection group

## Capacity Management Tools

* [Expire Old Snapshots (PowerShell)](https://github.com/bseltz-cohesity/scripts/tree/master/powershell/expireOldSnapsAndReduceRetention) This script expires/reduces the retention of existing snapshots in order to free up capacity (note that snapshots with datalock or legal hold can not be modified)
* [Storage Report (PowerShell)](https://github.com/bseltz-cohesity/scripts/tree/master/capacityTools/storageReport) This script generates a report of the storage consumption per protection group and per view.
* [Sizing Report](https://github.com/bseltz-cohesity/scripts/tree/master/capacityTools/sizingReport) This script generates a report that includes sizing information of the protected workloads
