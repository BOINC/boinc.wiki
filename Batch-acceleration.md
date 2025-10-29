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

