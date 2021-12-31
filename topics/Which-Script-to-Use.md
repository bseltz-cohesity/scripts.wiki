# Which Script Do I Use?

In some cases, there are multiple scripts that serve a similar use case, but behave in different ways. Here are some of the common use cases and descriptions of which script to use in various situations.

## Extending, Reducing and Expiring Existing Snapshots

There are multiple scripts for adjusting the retention of existing snapshots..

### When Cluster is Low on Space

If the cluster is low on space, and you want to delete snapshots older than X days, you can use the exipreOldSnaps script: <https://github.com/bseltz-cohesity/scripts/tree/master/capacityTools/expireOldSnaps>.

Keep in mind that you will have existing snapshots that are younger than X days but are still set with the old (longer) retention, so cluster usage will creep back up. If you also want to reduce the retention of those younger snapshots, then use the expireOldSnapsAndReduceRetention script instead: <https://github.com/bseltz-cohesity/scripts/tree/master/capacityTools/expireOldSnapsAndReduceRetention>

Note that the scripts above can only reduce retention, not extend it, and will only adjust the retention of snapshots if their retention is longer then the specified number of days.

### When Protection Policy has Changed

If you've changed the protection policy (which only affects the retention of future snapshots), and you want to adjust the retention of existing snapshots to match the policy, use the updateRetention script: <https://github.com/bseltz-cohesity/scripts/tree/master/powershell/updateRetention>. Note that existing snapshots will be set to expire based on the base retention of the policy, meaning that extended retentions are not considered, so existing long term (e.g. monthly) snapshots might get reduced in the process. This can be avoided by omitting the `-allowReduction` parameter and by using the `newerThan` parameter.

If you want to extend or reduce the retention of existing snapshots regardless of policy settings, or if you want to extend or reduce the retention of a specific snapshot (by date), use the changeLocalRetention script: <https://github.com/bseltz-cohesity/scripts/tree/master/powershell/changeLocalRetention>.

## Archiving Existing Snapshots

When the customer has unique scheduling requirements (e.g. needs to archive on the 15th of the month) or wants to archive from a replica cluster, you can use a script to perform the archiving.

### Archive Snapshots from the Specified Day of Week, Month, Year

You can use the archiveNow script <https://github.com/bseltz-cohesity/scripts/tree/master/powershell/archiveNow>. This allows you to specify the day of week, month, year. The script will find any snapshots that meet the criteria, and archive them if not already archived.

This script can be scheduled to run (via CRON or Windows Task Scheduler) every day or weekly, and it will look back in time to archive any snapshots as mentioned above).

### Archive the Latest Snapshot

If you just want to archive the lastet snapshot whenever the script runs, you can use the archiveNow-latest script <https://github.com/bseltz-cohesity/scripts/tree/master/powershell/archiveNow-latest>.

### Archive All Snapshots

If you want to archive all snapshots, use the archiveOldSnapshots script <https://github.com/bseltz-cohesity/scripts/tree/master/powershell/archiveOldSnapshots>. This is useful if you want to start archiving jobs that were not previously archived, or to archive snapshots to a new archive target, or archive all snapshots periodically.

### Archive and Extend Retention

If you want to orchestrate multiple retentions for both local snapshots and archives, you can use the archiveAndExtend script <https://github.com/bseltz-cohesity/scripts/tree/master/powershell/archiveAndExtend>. This script is a bit of a monster in that it has a lot of options and thoughtful consideration should be made before using. Consultation with an expert is highly recommended.

## Replicating Existing Snapshots

If you want to replicate old snapshots to a new replica cluster, use replicateOldSnapshots <https://github.com/bseltz-cohesity/scripts/tree/master/powershell/replicateOldSnapshots>

## Monitoring and Cancelling Copy Tasks

There are varios scripts for monitoring and cancelling copy tasks

### Cancelling Archive Tasks

archiveQueue <https://github.com/bseltz-cohesity/scripts/tree/master/powershell/archiveQueue>,
archiveQueueV2 <https://github.com/bseltz-cohesity/scripts/tree/master/powershell/archiveQueueV2> and

### Monitoring Archive Tasks

monitorArchiveTasks <https://github.com/bseltz-cohesity/scripts/tree/master/powershell/monitorArchiveTasks>
monitorArchivesV2 <https://github.com/bseltz-cohesity/scripts/tree/master/powershell/monitorArchivesV2>

### Cancelling Replication Tasks

replicationQueue <https://github.com/bseltz-cohesity/scripts/tree/master/powershell/replicationQueue>

### Monitor Replication Tasks

monitorReplicationTasks <https://github.com/bseltz-cohesity/scripts/tree/master/powershell/monitorReplicationTasks>
