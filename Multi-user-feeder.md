The current feeder (sched/feeder.cpp) has various options, e.g. to divide computing equally among apps,
or to accelerate batch completion by enumerating high-priority jobs first.
But it has no provision for dividing computing among multiple users (job submitters).
The new feeder (sched/feeder_user.php) provides this function.

Implementation notes:

* there are lots of jobs to send.
when a job is needed, we get one from the enumerator.
These may be in shmem and we skip them.
Jobs may be boosted in priority,
which moves them to the start of the next enum.
What we want to avoid: doing frequent enums
that are mostly or all already in shmem

* We run out of jobs to send.
This happens when we do an enum and everything is already in shmem.
In this case we don't want to enumerate
again until the stream has no jobs in shmem.

* A period of no jobs
Enums will return nothing, so they're cheap.
When a new job arrives we want to send it out fairly quickly,
like 10 sec or at most a minute

Logic:
```
JOB_STREAM fields
    bool paused
        last enum was empty or entirely in shmem
        don't start a new one until time t
    int n_inmem
        number of jobs currently in shmem
    num_rows
        # rows in event set
    num_left
        how many rows left in event set

feeder_loop()
    while 1:
        if !scan_work_array()
            sleep(1 or so)

bool scan_work_array():
    action = false
    for each slot s in shmem
        is s is empty
            if fill(slot):
                action = true
            else
                break
    return action

fill(slot):
    while 1:
        S = the highest-prio stream that is not paused
        if !S:
            break
        if S.get_job()
            return true  // job was inserted
        (S is now paused)
    return false

bool S::scan_result_set()
    while num_left>0
        mysql_fetch_row()
        num_left--
        if job is usable and not in shmem
            insert in shmem
            return true
    return false

bool S::get_job()
    if S.scan_result_set()
        return true
    mysql_query()
    num_left = mysql_num_rows
    if S.scan_result_set()
        return true
    paused = true
    return false
```