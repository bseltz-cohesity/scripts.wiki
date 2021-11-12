# Stay Up to Date

The Cohesity API Python function library (pyhesity.py) is updated periodically. You can always find the latest version here: <https://github.com/bseltz-cohesity/scripts/tree/master/python>

## What's New in 2021.11.10

Version 2021.11.10 of pyhesity.py has been published. We added functions to enable context switching: `getContext` and `setContext`. Also, since Cohesity is always expanding the list of services they offer, we added support for a new class of API end-points: `DMaaS` (Backup as a Service).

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

We can now write scripts to manage `DMaaS`. The first of example of this allows you to protect a list of Microsoft 365 user mailboxes: <https://github.com/bseltz-cohesity/scripts/tree/master/python/protectDmaasM365Mailboxes>
