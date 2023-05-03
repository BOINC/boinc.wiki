This is a proposal for BOINC-CLI,
a Linux command-line interface for submitting jobs to a BOINC server.
BOINC-CLI is intended to be simple;
it should be as easy to use as
[similar HTCondor commands](https://htcondor.com/htcondor-ce/v6/remote-job-submission/).
It should not require knowing anything about BOINC or Docker.

# Applications

A `job` consists of an application, command-line arguments, and input files.

An `application` is a set of files that may include

* Shell (sh) scripts
* Python programs (which may import installed Python modules)
* Compiled programs (which may dynamically link installed libraries)

One of these files is designated as the "main program".

BOINC-CLI collects these files, puts them in a VM, and runs them in a Docker container in the VM.



In each case, let’s assume that all files for an app are stored in a directory.

To submit a job:
```
boinc_run --app app_dir_path
```
Run this in a directory containing input files.  It makes a job with those input files, running the given app. The file “cmdline”, if present, contains command-line args.

To run multiple jobs, create a directory for each job, and put input files there.  Then do
```
boinc_run_jobs --app app_dir_path dir1 dir2 ...
```
To see the status of the job(s) started in the current directory:
```
boinc_status 
```
If the job failed, show info like stderr output.

To abort jobs started in the current directory.
```
boinc_abort
```
To fetch the output files of completed jobs started in the current directory.
```
boinc_fetch
```
Note: fancier features can be added to this, but the basic features are ultra-simple.  No XML editing, estimating job sizes, etc.

## Implementation
The implementation shouldn’t be that hard.  It’s based on technology we alreadyhave: boinc-server-docker and boinc2docker, and the remote job and file management mechanisms.

The server host setup script creates a BOINC project running in Docker containers, equipped with the VBox-based universal app, and some standard Docker containers, e.g. for Python apps.

On the submission host, each user has a directory ~/.boinc to contain various configuration and status files.  A file ~/.boinc/apps contains a list of applications that have been used.  Each one is identified by a directory path. We keep track of the mod time of the directory and the files in it; we maintain a Docker layer corresponding to the application.

The boinc_run command (a Python script) does the following:

1. Check ~/.boinc/apps to see whether we have a Docker layer for the app.  If not, build one using boinc2docker.
1. Use the remote file management mechanism to copy files (app and input) to the Apache container.
1. Use the remote job submission mechanism to submit the job.  Write its ID to a file.

boinc_status etc. use the remote job submission mechanism.