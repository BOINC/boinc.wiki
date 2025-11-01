## The batch completion problem

A typical app might have jobs that take average ~1 hour CPU time to complete.
But the turnaround time on a particular host H may be higher because:

* H has a large work buffer, and other jobs must complete before this one starts
* H computes only sporadically
* H is slower than average

So turnaround time on H could be several days.
So the 'max delay' setting for the app may need to be, say, 1 week.

If there's a large batch - say 1000 jobs - some of them will get sent to
hosts that never complete them.
After a week these jobs time out and we resend them to other hosts.
But some of these hosts may never complete them, or complete them
with large turnaround time.

As a result, the 'makespan' of the batch - the time from submission to 100% completion -
may be several weeks.

We'd like to reduce batch makespan using scheduling techniques;
we call this 'batch acceleration'.

## Proposed design

Our goal is to reduce makespan with minimal complexity.
We're not concerned with performance;
current projects have a few thousand hosts, not millions.

The basic idea: mark certain hosts as 'low turnaround time' (LTT)
for particular app versions.
Mark the last 10% or so of jobs in each batch as 'high priority'.
Use LTT hosts to run high-priority jobs.

This involves several components:

* Scheduler: generate a 'job log' file, with a line for each reported job;
enforce the above scheduling rule.
* Transitioner: write to log file for timed-out jobs
* batch_stats.php (new): periodically scan the job log file, compute statistics;
mark hosts as LTT;
if there are enough LTT hosts for an app, mark it as accelerated
* batch_accel.php (new): periodically scan in-progress batches,
identifying those that need acceleration.
Mark jobs as high-priority, and possibly create new instances.

## Data

Job log file format:
```
result ID
WU ID
host ID
batch ID
app version ID
sent_time
received_time
client state
```

Flagging host_app_versions as LTT: add a field low_turnaround tinyint

Flagging apps as accelerated: add a field accelerated tinyint

## batch_stats.php

Runs every hour or so.

Skip (and delete) job log entries older than, say, 2 weeks.

First pass:
* Group entries by batch.
* For each batch with at least 50% success jobs,
compute mean TT of success jobs.

Second pass:
* For each job in such a batch, its 'TT ratio' is TT/mean if success,
~10 if not.

For a host H and app version AV, the 'average TT ratio' ATTR(H, AV)
is the average of TT ratios of its jobs using AV (over all batches).

Clear HAV.low_turnaround

For each AV, find the median M of ATTR(H, AV).
For a given H,
set HAV.low_turnaround if ATTR(H, AV) is less than M*1.5,
and < 1.

Note: the distribution of ATTR is generally a big clump below some level,
with a bunch of outliers.
We want to exclude the outliers.

For each app A,
let N = # of hosts that completed a job for this app,
M = # of hosts marked as low_turnaround for some AV of this app.
Set A.accelerated is N > 100 and M > N*.1

## Scheduler

Write job log entries for completed jobs.

Job selection:
```
if a job is high priority and app is accelerated
    if we're using a LTT HAV
        boost job score
    else
        lower job score
        (and maybe don't send at all unless job has been in shmem > 20 min)
```

## Transitioner

Write job log entries for timed-out jobs.

## batch_accel.php

Runs every hour or so.
```
For each in-progress batch B that's at least 90% complete:
    if app is accelerated
        For each uncompleted WU
            mark WU as high priority
            mark its unsent results as high priority
            if no unsent results,
                and in-prog results are older than average TT,
                and #results < max_total_results
                increment wu.target_nresults, schedule transition
    else
        set all incomplete WUs and unsent results to zero priority

```

## Feeder

Ideally, we want both high and low prio jobs in shmem,
so we'll have jobs for both LTT and non-LTT hosts.
But this conflicts with e.g. dividing slots between apps.
So probably better to enumerate by priority, then create time.

This may sometimes fill shmem with high-prio jobs.
If we use the above scheduling policy,
non-LTT hosts get jobs for 20 min (or not at all).
But maybe this isn't a problem.
If the above mechanisms work as intended,
high-prio results will exist only if
there are a reasonable number of LTT hosts for that app.
These hosts will arrive and get the high-prior jobs.

## Issues

The above treats all BUDA science apps and variants as a single app version.
It won't work as intended in situations where e.g.
a host succeeds with CPU variants but fails with GPU variants.
