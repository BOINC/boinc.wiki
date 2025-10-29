## The batch completion problem

A typical app might have jobs that take average ~1 hour CPU time to complete.
But the turnaround time on a particular host H may be higher because:

* H has a large work buffer, and other jobs must complete before this one starts
* H computes only sporadically
* H is slower than average

So the turnaround time on H could be several days.
So the 'max delay' setting for the app may need to be, say, 1 week.

If there's a large batch of jobs - say 1000 - some of them will get sent to
hosts that never complete them.
After a week these jobs time out and we resend them to other hosts.
But some of these hosts may never complete them, or complete them
with large turnaround time.

As a result, the 'makespan' of the batch - the time from submission to 100% completion -
may be several weeks.

We'd like to reduce batch makespan using scheduling techniques;
we call this 'batch acceleration'.

## Proposed design

Our goal is to reduce makespan somewhat with minimal complexity.
We're not concerned with performance;
current projects have a few thousand hosts, not millions.

The basic idea: mark certain hosts as 'low turnaround' (for particular app versions).
Mark the last 10% or so of each batch as 'high priority'.
Use low-turnaround hosts to run high-priority jobs.

This involves the following components:

* Scheduler: generate a 'job log' file, with a line for each reported or timed-out job;
enforce the above scheduling rule.
* batch_stats.php (new): periodically scan the job log file,
compute statistics, and mark hosts as low-turnaround.
* batch_accel.php: periodically scan in-progress batches,
identifying those that need acceleration.
Mark jobs as high-priority, and possibly create new instances.

