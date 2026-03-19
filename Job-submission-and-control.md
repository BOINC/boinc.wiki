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

* [Input and output templates](Job-templates)

Some forms of job submission allow you to use per-job templates.

## Local job submission

These mechanisms require server login access,
either to run BOINC-supplied CLI programs,
or to develop and run your own job-submission programs.

* [[Local job submission]]
* [[Work generators]]

Before submitting a job,
you must 'stage' its input files:
moving or copying them to a directory hierarchy from where
clients can download them.

* [[Staging input files]]

## Web-based job submission

In this approach, jobs are submitted via a web interface
(which you must develop, typically in PHP)
running on your project's web site.
Typically input files are managed using
the 'user file sandbox' feature of BOINC.

* [[Web-based job submission]]
* [[User file sandbox]]

Examples of this approach include:

* [The job-submission part of BUDA](https://github.com/BOINC/boinc/blob/master/html/user/buda_submit.php)
* The [Autodock job submission interface]https://github.com/davidpanderson/boinc_central/blob/main/autodock.php) used in BOINC Central.

## Remote job submission

In this approach, input file management and job submission
are done using Web RPCs (XML over HTTP).
You can use this to build Web-based or automated job processing
systems that run on remote computers
(i.e., not the project server).
BOINC provides bindings of the RPCs in several languages
(Python, PHP, C++) so you can build systems in
a language of your choice.

* [[Remote input file management]]
* [RPCs for Job submission, monitoring, and control](RemoteJobs)
* [Remote access to output files](RemoteOutputFiles)
* [Logging of remote job submission](RemoteLogs)

## Job keywords

BOINC has a system of 'keywords'
describing the science area and geographical location
of project and jobs.
Volunteers can express affinity or non-affinity with keywords.

* [[Job keywords]]

The [create_work script](Local-job-submission) lets you associate
keywords with jobs.
The BOINC scheduler can be configured to
preferentially dispatch jobs to volunteers based
on keywords.


## Managing multiple job submitters
* [Access control and quotas](MultiUser)
* [Prioritizing jobs](MultiUserPriority)

## Canceling jobs

You can cancel jobs after they are submitted.

* [[Canceling jobs]]

## Targeted jobs
* [Broadcast and targeted jobs](AssignedWork)
* [Single job submission](SingleJob)
* [Multi-size applications](MultiSize)
* [Condor/BOINC integration](CondorBoinc)
* [Pinning jobs to app version numbers](JobPinning)

## Job dispatch policy

* [Accelerated batch completion](Batch-acceleration)
