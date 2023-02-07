Ashanyah Israel 2/7/23

BACKUPS

Full - everything

Incremental: from last full backup starting from there then and adding a little increment back ups 

Differential backup Term- (REWATCH CALLS 1) since the last full back up

HOT & COLD SITES: (servers stored off site)

Off- site backup strategies
- A HOT SITE is ready on the moments notice to take over for the failed production site and is the most expensive option
    - People can put Malware that can start running after the hotsite is activated
- COLD SITES take a long time to spin up but are less costly than hot sites
    - Cold site can’t run anything because its just data ( very safe way to store data)

- WARM SITE - takes some time to spin up but not as long as cold sites and middling costs to maintain

KEY CONCEPTS:
	A CLUSTER is a set of servers / multiple servers may be running multiple version of the same service
	- if one of the clusters fails and goes down the other cluster can pick up where the down cluster left off

(Containers- apps no operating system and they are smaller and lighter weight and only running the service needed to run JUST the application)

A Live migration near stops running

HIGH AVAILABILITY is achieved when redundancy is implemented in case the 1st server goes down

FAILOVER occurs when the primary(server/ hardware/ VM(OS) fails and switches/ failover to another machine automatically/ failsafe

VIRTUALBOX SNAPSHOT

VistualBox:( all these features are within virtual box not Windows Operating system)

Create:
￼
Only thing be careful about taking too many snapshots because they can take up a lot of space …
You can revert back and forward between snapshots too: 
A forking timelines:
￼
Can experiment and play without burning the whole thing down at once.
Sometimes I may want to clear out a slight change made on a previous lab

Export to OVA:
Backup and load a new VM

Save state:
This is not backup
It’s a freeze in place.. an alternative to shutting down all the way ( it does not take up any resources and can restart from the state you left off )

SYSTEM RESTORE (feature of Windows operating system not Virtual Box)
- effects system level things:
￼

Clone/cloning:
￼
It’s gonna do the copy and pasting to get hub
￼
￼
￼
<￼pics>
￼
￼
To save everything: command s to save (then the white dot will go away… no auto save)

￼

Changes
￼
￼
￼
