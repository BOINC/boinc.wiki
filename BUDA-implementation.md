On the server, there is a single BOINC app; let's call it 'buda'.
This has app versions for the various platforms (Win, Mac, Linux)
Each app version contains the Docker wrapper built for that platform.

Each science app variant is a collection of files:

User-supplied files:
* A Dockerfile
* a config file, `job.toml`
* A main program or script
* Other files

Generated files:

* `variant.json`, which has info about the variant.

The set of science apps and variants is stored in
a directory hierarchy of the form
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

This is similar to BOINC's hierarchy of apps and app versions, except:

* It's stored in a directory hierarchy, not in database tables
* Science app variants are not associated with platforms
(since we're using Docker).
* It stores only the current version, not a sequence of versions
(that's why we call them 'variants', not 'versions').

## Validators and assimilators

In the current BOINC architecture,
each BOINC app has its own validator and assimilator.
If multiple science apps "share" the same BOINC app,
we'll need a way to let them have different validators and assimilators.

This could be built on the script-based framework;
each science app could specify the names
of validator and assimilator scripts, which would be stored in workunits.

## Interfaces to BUDA

BOINC provides a web interface for managing BUDA apps
and submitting batches of jobs to them.
Other interfaces are possible;
e.g. we could make a Python-based remote API
that could be used to integrate BUDA into other batch systems.
