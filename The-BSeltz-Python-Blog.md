# Stay Up to Date

The Cohesity API Python function library (pyhesity.py) is updated periodically. You can always find the latest version here: <https://github.com/bseltz-cohesity/scripts/tree/master/python>

## What's new in 2022.09.21

* API log was updated to rotate at 1MB and include call stack info.
* apiauth: password can be updated or stored by simply using the -password parameter
* Support for V2 Session authentication
* Improved failure mode detection/logging

## What's New in 2021.12.07

Version 2021.12.07 has been released. Support for multifactor authentication has been added.

### Using Totp MFA

```bash
>>> from pyhesity import *
>>> apiauth(vip='mycluster', username='myuser', mfaCode='544864')
Connected!
```

### Using Email MFA

```bash
>>> from pyhesity import *
>>> apiauth(vip='mycluster',username='myuser',emailMfaCode=True)
Enter emailed MFA code: 
Connected!
```

## What's New in 2021.11.15

Version 2021.11.15 of pyhesity.py has been published. New features include:

* functions to enable context switching: getContext and setContext
* Support for DMaaS
* Support for Helios Reporting V2
* Support for Helios On Prem
* dateToString function
* usecsToDate formatting

### Context Switching

Context switching allows you to authenticate to multiple Cohesity clusters, and switch back and forth without having to re-authenticate (which can take a few seconds and generates a new auth token each time). To perform context switching, you authenticate to a Cohesity cluster, store that context in a variable using `getContext`, authenticate to another cluster and store that context, then you can use `setContext` to switch contexts. For example:

```python
# import pyhesity.py
>>> from pyhesity import *

# authenticate to cluster1
>>> apiauth('cluster1','admin')
Connected!

# store the context in a variable
>>> thiscontext = getContext()

# authenticate to cluster2
>>> apiauth('cluster2','admin')
Connected!

# store the context in a variable
>>> thatcontext = getContext()

# switch context to cluster1
>>> setContext(thiscontext)

>>> api('get','cluster')['name']
'CLUSTER1'

# switch context to cluster2
>>> setContext(thatcontext)

>>> api('get','cluster')['name']
'CLUSTER2'
```

### DMaaS Support

We can now write scripts to manage DMaaS. The first of example of this allows you to protect a list of Microsoft 365 user mailboxes: <https://github.com/bseltz-cohesity/scripts/tree/master/python/protectDmaasM365Mailboxes>

### Helios Reporting V2

We can now write scripts to generate the new Helios v2 Reports. This first example of this allows you to generate the Helios v2 Failure Report: <https://github.com/bseltz-cohesity/scripts/tree/master/reports/heliosV2/python/heliosFailureReport>

### Helios On Prem Support

You can now connect to HElios On Prem like so:

```python
>>> from pyhesity import *
>>> apiauth(vip='myhelios.mydomain.net',username='myusername@mydomain.net',helios=True)
Connected!
>>> heliosCluster('Cluster1')
>>> jobs = api('get','protectionJobs')
>>> print(jobs[0]['name'])
My Protection Job1
```

### dateString function

```python
>>> from pyhesity import *
>>> from datetime import datetime
>>> now = datetime.now()
>>> dateToString(now)
'2021-11-15 10:57:45'
>>> dateToString(now, fmt='%Y-%m-%d')
'2021-11-15'
```

### usecsToDate formatting

```python
>>> from pyhesity import *
>>> from datetime import datetime
>>> now = datetime.now()
>>> usecs = dateToUsecs(now)
>>> usecsToDate(usecs)
'2021-11-15 10:57:45'
>>> usecsToDate(usecs, fmt='%Y-%m-%d')
'2021-11-15'
```
