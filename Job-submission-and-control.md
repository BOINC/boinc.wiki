BOINC provides several ways to submit jobs,
and to supply input files for jobs.

## Input and output templates

A job has sets of input and output files.
Each of these includes a **logical name** (the name by which the
app refers to the file) and some other attributes
(for example, a limit on the size of output files).

In most cases, this information is that same for
all jobs of a given app,
and is described by per-app **template files**:

* [Input and output templates](JobTemplates)

Some forms of job submission allow you to use per-job templates.

## Local job submission

These mechanisms require server login access,
either to run BOINC-supplied CLI programs,
or to develop and run your own job-submission programs.

Before submitting a job,
you must 'stage' its input files:
moving or copying them to a directory hierarchy from where
clients can download them.

* [[Staging input files]]
* [[Local job submission]]
* [Work generators](WorkGeneration)

## Web-based job submission

* [Local web-based job submission](WebSubmit)
  * [[User file sandbox]]
  * Examples: Autodock? [LAMMPS](LammpsRemote), [Tree threader](TreeThreader)

## Remote job submission

* [[Remote job submission]]
  * [[Remote input file management]]
  * [Remote access to output files](RemoteOutputFiles)
  * [Job submission, monitoring, and control](RemoteJobs)
  * [Logging of remote job submission](RemoteLogs)

## Job keywords

* [Job keywords](JobKeywords)

## Managing multiple job submitters
* [Access control and quotas](MultiUser)
* [Prioritizing jobs](MultiUserPriority)

##
* [Canceling jobs](CancelJobs)

## Targeted jobs
* [Broadcast and targeted jobs](AssignedWork)
* [Single job submission](SingleJob)
* [Multi-size applications](MultiSize)
* [Condor/BOINC integration](CondorBoinc)
* [Pinning jobs to app version numbers](JobPinning)

## Job dispatch policy

* [Accelerated batch completion](Batch-acceleration)
