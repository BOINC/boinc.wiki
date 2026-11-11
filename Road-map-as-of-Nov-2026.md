BOINC development in the past few years has reflected
several related paradigm shifts.
We used all of these in BOINC Central, and in [BUDA](BUDA-overview).
They can be used ala carte as well, by other BOINC projects.

## Job submitters ('users') don't log into the server

This has several dimensions:

* Uploading and managing files is done through the 'sandbox' web interface.
* Job submission, monitoring, and control are done via web interfaces.
* Output files are retrieved via web interfaces.

This means that users don't have to know Linux,
and it reduces the extent to which projects have to trust users.

## Multiple job submitters per project

Job submitters on a project have accounts, same as volunteers.
They have to be logged in to do anything.
An access control system limits what apps a user can submit jobs to,
how many outstanding jobs they can have,
and what fraction of the project's computing power they get.

## Batches of jobs, not streams of jobs

Users submit jobs in 'batches' (up to 10000s of jobs).
The system tries to finish batches before starting new ones.
When the user is done with a batch, they can 'retire' it,
after which its files are removed from the server.
This simplifies things, internally and externally.

## Files are not immutable

Internally they're still immutable,
but from the user's perspective they're not.
A user can upload a new version of a file to their sandbox
without being forced to give it a different name.

## Docker and its advantages

With BUDA, there's no more BOINC API,
no more building for different platforms,
no more worrying about the host software environment.

Actually that's not quite true.
You can still make a variant of your app that runs natively on ARM,
or that uses a GPU.
You can use the plan class mechanism for deciding
which hosts a variant can run on.

## De-emphasize replication-based result validation

This was always a can of worms, because of numerical differences
between processors.
It served two purposes:
- detect bad results due to hardware errors.
    Most projects found that these are rare, and they may not matter.
- detect cheating - i.e, people faking computing in order to get credit;
    see below.

We haven't removed the replication-based mechanisms,
but BUDA doesn't use them.
My view is that if a project wants to do replication-based validation,
they can do it externally to BOINC.

## De-emphasize credit

The idea that credit ~ FLOPs was a can of worms.
Science United instead shows volunteers the amount of CPU time and GPU time.
These can be sort of cheat-proofed based on elapsed time.
AFAIK no one has tried to cheat.

# Future work

* Get GPU types other than NVIDIA working in BUDA.
* Get sticky files and locality scheduling working in BUDA.
