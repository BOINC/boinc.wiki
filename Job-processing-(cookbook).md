This cookbook shows how to create job processing programs
(work generator, validator, and assimilator).
We'll write these in Python,
using C++ programs (supplied by BOINC) to do the low-level work.
We could work directly in C++;
that would be more efficient but more complex.

We'll use the same example application as in the previous cookbooks:
it takes a text file and converts it to uppercase.
We'll assume that you've already created a project
and deployed this app (perhaps using VirtualBox),
and that the app name is ```worker_vm```.

In this example, you can create a directory
containing input files - potentially thousands of them.
Then - with one command - you can create a batch of jobs,
one per input file.

The validator will make sure that output files are uppercase.
We'll use two-fold replication, and will accept results
only if the two instances produce the same result.

The assimilator will put the output files into a new directory.

This is, of course, a toy example.
But it should be straightforward to use the mechanisms
to handle real applications.

## Set up user permissions

* If you haven't already done so, create an account on the BOINC project.
  Make a note of your user ID (an integer, shown on your user page).
* Go to the project's admin web page.
* Click `User job submission privileges`.
* Click 'Add user'.
* Enter your user ID and click OK.
* Select 'All apps' and click OK.

## Work generator

We'll use an existing script called ```demo_submit_batch```
which is used as follows:
```
bin/demo_submit_batch user_id app_name infile_dir
```
It creates a batch of jobs for the given app,
owned by the given user.
It creates one job for each file in the given directory.
It can be used with any app that takes a single input file;
in this case we'll use it with ```worker```.

The source for ```demo_submit_batch``` is [here](https://github.com/BOINC/boinc/blob/master/tools/demo_submit_batch).
Let's look at how it works, so that you can adapt it to your own apps.

```python
    files = []
    for entry in os.scandir(dir):
        if not entry.is_file():
            raise Exception('not file')
        files.append(entry.name)
```
This makes a list of the files in the input file directory.

```python
    cmd = [
        'bin/create_batch',
        '--app_name', app_name,
        '--user_id', str(user_id),
        '--njobs', str(len(files)),
        '--name', '%s__%d'%(app_name, int(time.time()))
    ]
    ret = subprocess.run(cmd, capture_output=True)
    if ret.returncode:
        raise Exception('create_batch failed (%d): %s'%(ret.returncode, ret.stdout))
    batch_id = int(ret.stdout)
```
This creates a batch by running a BOINC-supplied program, ```create_batch```.
It parses the batch ID written by this program.

```python
    cmd = ['bin/stage_file', '--copy', dir]
    ret = subprocess.run(cmd, capture_output=True)
    if ret.returncode:
        raise Exception('stage_file failed (%d): %s'%(ret.returncode, ret.stdout))
```
This stages the input files, copying them from the input file directory
to the project's download hierarchy.

```python
    fstr = '\n'.join(files)
    cmd = [
        'bin/create_work',
        '--appname', app_name,
        '--batch', str(batch_id),
        '--stdin'
    ]
    ret = subprocess.run(cmd, input=fstr, capture_output=True, encoding='ascii')
    if ret.returncode:
        raise Exception('create_work failed (%d): %s'%(ret.returncode, ret.stdout))
```
This creates the jobs using a BOINC-supplied program ```create_work```.
The ```--stdin``` tells ```create_work``` that job descriptions will be passed via stdin, one per line.
In this case each job description is just the name of the input file.
It could also include command-line parameters;
see [details](CreateWork).

```python
    cmd = ['bin/create_work', '--enable', str(batch_id)]
    ret = subprocess.run(cmd, capture_output=True)
    if ret.returncode:
        raise Exception('enable batch failed (%d): %s'%(ret.returncode, ret.stdout))
```

This marks the batch as in progress.

## Validator

Our validator will use two Python scripts.
The first one, ```validate_init.py```, checks whether an output
file is valid - in this case, whether it's all uppercase -
and exits 0 or 1 accordingly.
```python
def is_uc(path):
    with open(path) as f:
        data = f.read()
    return data == data.upper()

exit(0 if is_uc(sys.argv[1]) else 1)
```
The second one, ```validate_compare.py```,
checks whether 2 output files are identical:
```python
def read(path):
    with open(path) as f:
        data = f.read()
    return data

exit(0 if read(sys.argv[1])==read(sys.argv[2]) else 1)
```

These scripts are in the BOINC source tree,
in ```samples/worker```.
Copy them to ```~/projects/test/bin```.

Add the following to ```~/projects/test/config.xml```,
in the ```<daemons>``` section:

```xml
<daemon>
   <cmd>script_validator --app worker --init_script "validate_init.py" --compare_script "validate_compare.py" </cmd>
   <output>validator_worker.out</output>
   <pid_file>validator_worker.pid</pid_file>
</daemon>
```
## Assimilator

The assimilator moves the output file
of the canonical job instance to a directory ```sample_result/<batch_id>/```:

```python
batch_id = sys.argv[1]
outfile_path = sys.argv[2]
fname = os.path.basename(outfile_path)
outdir = 'sample_results/%s'%(batch_id)
os.system('mkdir -p %s'%(outdir))
os.system('mv %s %s/%s'%(outfile_path, outdir, fname))

```

This script is in the BOINC source tree,
in ```samples/worker```.
Copy it to ```~/projects/test/bin```.

Add the following to ```~/projects/test/config.xml```,
in the ```<daemons>``` section:

```xml
<daemon>
   <cmd>script_assimilator --app worker --script "assimilate.py batch_id files"</cmd>
   <output>assimilator_worker.out</output>
   <pid_file>assimilator_worker.pid</pid_file>
</daemon>
```

## Processing a batch of jobs

In the BOINC server, restart the project
and make a director for input files:
```
cd ~/projects/test
bin/stop
bin/start
mkdir infiles
```
Put some text files into ```infiles/```.
As many as you want; long, short, doesn't matter.

Submit a batch of jobs:
```
bin/demo_submit_batch worker infiles
```

This will submit the jobs, one per input file.
Go to your BOINC client and update the test project;
it should start downloading and processing the jobs.

To monitor the progress of the jobs,
go to the project web site.
The 'Computing' menu will now contain a 'Job submission' item.
Select that.

You'll see a list of batches you've submitted.
The one you just submitted will probably still be in progress.
You can see the status of its jobs.

Reload the page.
When all the jobs are completed the batch will
move to 'Completed batches'.
At that point the output files will be on
the server in ```~/projects/test/sample_results/batchid```.
