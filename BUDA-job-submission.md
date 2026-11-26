BUDA job submission is done through the project's web site.
In the following, we'll assume that

* You have an account with job submission permissions.
* You're logged into your account on a browser.
* You've created a [science app and a variant](BUDA apps).

# Batch files

You submit BUDA jobs in 'batches',
which can consist of a single job or thousands of jobs.
The jobs in a batch have different input files,
different command-line arguments, or both.

A batch of jobs is described by a 'batch file':
a .zip file containing one directory per job.
Each directory contains the input files for that job,
and an optional file `cmdline` containing command-line argments
to be passed to the main program.

If there are input files shared among all jobs,
these can be put in a directory `shared_input_files`.
This can save disk space in some cases.

For example, suppose that the app takes input files
`file1`, `file2`, and `file3`,
and that all jobs use the same `file1` but
different `file2` and `file3`.
In this case the batch file could contain
```
shared_input_files/
    file1
jobname1/
    [cmdline]
    file2
    file3
    ...
jobname2/
    [cmdline]
    file2
    file3
    ...
...
```
The file names in the shared directory and in each job directory must match
the science app's list of input file names.
Each job must have all the input files.

Unix: to create the .zip file, cd into the batch directory and type
```
zip -r batch.zip .
```

Windows: right-click in an Explorer window.
Select New / Compressed (zipped) Folder.
Drag the directories into this folder.

# Input files: advanced features

By default, input files are contained in the batch file.
When the batch is submitted, the files are extracted
and stored on the server.
They're sent to volunteer computers as jobs are dispatched.
After the jobs are finished, they're deleted from the client.
When the batch is retired, they're deleted from the server.

This protocol doesn't work well in some cases:
for example, if there's a very large input file that's used
by jobs in multiple batches.
Once it's been downloaded by a client,
it should remain there until no further batches will use it.

To handle cases such as this, the batch file can include
'input file descriptors' in place of input files.
These are [TOML](https://toml.io/en/) files
with names of the form `<infile>.toml`.
The contents of the file can include:
```toml
sandbox_name = "name"
sticky = true
url = "https://a.b.c/name"
```
`sandbox_name` is the name of the file in your
[[user file sandbox]] (you must put a copy of it there).

`sticky`, if true, says that the file should remain resident
on clients after jobs using it are completed.
BUDA keeps track of sticky files,
and provides a web interface allowing users
to keep track of the sticky files they've created,
and 'release' them when they have no plans to use them again.
Sticky files are deleted from clients after they're released.

`url` specifies a URL from which the file should be downloaded
by clients - typically a CDN (content distribution network).
This reduces server bandwidth requirements.
It's up to the user to make sure the file is accessible
at that URL, and that it exactly matches the file in the user's sandbox.

# Submitting jobs

You can submit jobs to a BUDA app as follows:

* Prepare a batch file and upload it to your [[user file sandbox]].

* Select `Job submission / Submit jobs`.

* Click BUDA.

* Click on the app.

* In the resulting form, select the batch file.

* You can specify command-line arguments to be
passed to all jobs in the batch.
You can also have per-job command-line arguments in the batch file;
in this case the batch-level arguments are passed before
the job-level arguments.

* You can enable debugging output.
This will include all Docker commands and their output
in the stderr output of each job.
This is useful for debugging problems with your Dockerfile.

# Monitoring a batch

After submitting a batch of jobs,
you're taken to a web page for the batch.
This shows, among other things,
how many of the jobs have completed.
Reload the page to update this information.

You can click on a job to see its status
(and if it failed, the stderr output).
You can view or download its input files.

# Retrieving output files

On the batch page, you can click to download a zip file
of the output files of all completed jobs.
These filenames have the form

`batch_<batchid>__job_<jobname>__file_<filename>`

where 

* `batchid` is the (integer) ID of the batch;
* `jobname` is the job name (the directory name from the batch file);
* `filename` is the name of the output file as written by the app.

# Retiring batches

When you're done with the batch, you can 'retire' it.
This removes its input and output files from the server.
