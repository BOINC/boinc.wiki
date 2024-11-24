On the server, there is a single BOINC app; let's call it 'buda'.
This has app versions for the various platforms (Win, Mac, Linux)
Each app version contains the Docker wrapper built for that platform.

Each science app variant is a collection of files:

* A Dockerfile
* a config file, `job.toml`
* input and output templates
* A main program or script
* Other files
* A file 'file_list' listing the other files in template order.

The set of science apps and variants is represented
by a directory hierarchy of the form
```
project/buda_apps/
    <sci_app_name>/
        cpu/
            ... files
        <plan_class>/
            ... files
        ...
    ...
```
Note: you can build this hierarchy manually but
typically it's maintained using a web interface; see below.

This is similar to BOINC's hierarchy of apps and app versions, except:

* It's represented in a directory hierarchy, not in database tables
* Science app variants are not associated with platforms
(since we're using Docker).
* It stores only the current version, not a sequence of versions
(that's why we call them 'variants', not 'versions').

## BUDA is not polymorphic

Conventional BOINC apps are 'polymorphic':
if an app has both CPU and GPU variants,
you submit jobs without specifying which one to use;
the BOINC scheduler makes the decision.

It would be possible to make BUDA polymorphic,
but this would be complex, requiring significant changes to the scheduler.
So - at least for now - BUDA is not polymorphic.

When you submit jobs you have to specify which plan class to use.
This could be a slight nuisance:
a plan class could have little computing power,
and you might avoid using it, but then you wouldn't get the power.

## Validators and assimilators

In the current BOINC architecture,
each BOINC app has its own validator and assimilator.
If multiple science apps "share" the same BOINC app,
we'll need a way to let them have different validators and assimilators.

This could be built on the script-based framework;
each science app could specify the names
of validator and assimilator scripts,
which would be stored in workunits.

## Interfaces

BOINC provides a web interface for managing BUDA apps
and submitting batches of jobs to them.
Other interfaces are possible;
e.g. we could make a Python-based remote API
that could be used to integrate BUDA into other batch systems.

## Implementation notes

BUDA will require changes to the scheduler.

Currently: given a job, it scans app versions,
looking for one host can accept based on plan class.
That won't work here.
The plan class is already fixed.

Instead:
* add plan_class field to workunit (or could put in xml_doc)
* if considering sending a WU to a host, and WU has a plan class
    * skip if no app version with that platform / plan class (e.g. can't send metal job to Win host)
    * skip if host can't handle the plan class

## If we wanted to make BUDA polymorphic

* The scheduler would have to scan the `buda_apps` dir structure (or we could add this info to the DB).

* Jobs are tagged with BUDA science app name.
* The scheduler scans versions of that science app.
* If find a plan class the host can accept, build wu.xml_doc based on BUDA app version info.

The above is possible but would be a lot of work.
