## Concepts and terms

A **workunit** is a computation to be performed: a job.
It may include any number of input files.
It has various attributes, such as resource requirements and deadline.
A workunit is associated with an application, not with an application version.
In other words, you don't specify what platform the job is to be run on.

A **result** describes an instance of a computation, either unstarted, in progress, or completed.
Each result is associated with a workunit.
There may be several instances, or "replicas", of a given workunit.

## Input and output templates

Each 
* [Input and output templates](JobTemplates)

## Local job submission

* [Staging input files](JobStage)
* [Submitting jobs locally](JobSubmission)
* [Work generators](WorkGeneration)
* [Local web-based job submission](WebSubmit)
  * [[User file sandbox]]
  * Examples: Autodock? [LAMMPS](LammpsRemote), [Tree threader](TreeThreader)

## Remote job submission

* [[Remote job submission]]
  * [Job-based input file management](RemoteInputFiles)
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
