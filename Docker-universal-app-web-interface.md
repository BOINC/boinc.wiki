There are various possible interfaces for job submission to BUDA.
We could make a Python-based remote API.
We (or others) could use this API to integrate it into batch systems.

But for starters, I propose implementing a generic (all-application)
web-based job submission system.
This uses the per-user file sandbox system.

## Managing science apps

First, there's a web interface for managing BUDA science apps
This shows you the set of existing apps,
and lets you edit them or create a new one.
The form for this includes

* select (from file sandbox) a set of 'app files'.  Must include
    * a Dockerfile
    * a main prog to run in container
    * other files if needed
    * info per file: logical name, copy flag
* select a plan class (CPU/GPU)
* list of input files (logical name, copy_file)
* list of output files (logical name)
* cmdline (passed to main prog for all jobs)

## Submitting jobs

The form for submitting jobs:

* select a BUDA science app and plan class
* select (from the file sandbox) a zip file of job descriptions.
This has one dir per job:
```
jobname/
    [cmdline]
    file1 (logical name)
    ...
...
```
* batch name (optional)

Issue:
should this system manage file immutability?
If so,
the above filenames are logical and don't need to be unique;
e.g. input files for different jobs can have the same name.
The system will create unique physical names.

