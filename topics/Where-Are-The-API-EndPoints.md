# Where Are All The API Endpoints?

There are quite a few classes of API endpoints with various URL locations. Here's the current list:

## V1 Public API Endpoints

Root URL: <https://MYCLUSTER/irisservices/api/v1/public>

Example URL: <https://MYCLUSTER/irisservices/api/v1/public/protectionJobs>

PowerShell Example:

```powershell
api get protectionJobs
```

## V1 Internal API Endpoints

Root URL: <https://MYCLUSTER/irisservices/api/v1>

Example URL: <https://MYCLUSTER/irisservices/api/v1/backupsources>

PowerShell Example:

```powershell
api get /backupsources?envTypes=19
```

## Nexus API Endpoints

Root URL: <https://MYCLUSTER/irisservices/api/v1/nexus>

Example URL: <https://MYCLUSTER/irisservices/api/nexus/cluster/status>

PowerShell Example:

```powershell
api get /nexus/cluster/status
```

## V2 API Endpoints

Root URL: <'https://MYCLUSTER/v2'>

Example URL: <https://MYCLUSTER/v2/data-protect/protection-groups>

PowerShell Example:

```powershell
api get -v2 data-protect/protection-groups
```

## Helios Multi-cluster Management API Endpoints

Root URL: <https://helios.cohesity.com/mcm>

Example URL: <https://helios.cohesity.com/mcm/clusters/connectionStatus>

PowerShell Example:

```powershell
api get -mcm clusters/connectionStatus
```

## Helios Multi-cluster Management V2 API Endpoints

Root URL: <https://helios.cohesity.com/v2/mcm>

Example URL: <https://helios.cohesity.com/v2/mcm/cdata-protect/policies>

PowerShell Example:

```powershell
api get -mcmv2 data-protect/policies
```

## Helios Reporting V2 API Endpoints

Root URL: <https://helios.cohesity.com/heliosreporting/api/v1/public>

Example URL: <https://helios.cohesity.com/heliosreporting/api/v1/public/reports>

PowerShell Example:

```powershell
api get -reportingV2 reports
```
