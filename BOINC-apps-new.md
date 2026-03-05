## Applications and app versions

In BOINC terminology, an **application** is not a single program;
it's a set of programs (for different platforms and processor types)
that compute the same thing.
These individual programs are called **app versions**.

You can create applications using the admin web interface,
or using a CLI tool called [[xadd]].

Jobs are submitted to applications, not app versions.
BOINC decides what app version to use when sending a job to a host.

## Platforms and plan classes

A **platform** is the combination of an operating and processor type.
App versions are associated with platforms.

Some app version have more specific requirements;
e.g. they may require a GPU of a particular vendor and model.
Each set of requirements is called a **plan class**.
BOINC defines a set of plan classes, and you can define your own.
An app version can be associated with a plan class as well as a platform.

* [[Developing and deploying apps versions new]]

## The job processing pipeline

Once you have an app and app version,
you'll want to submit jobs to it.
There are several options for this:

* [[Job submission and control new]]

Before submitting jobs, however, you'll need to
move input files to the server,
and 'stage' them for downloading by clients:

* [[Input file paradigms]]

And once jobs complete, you'll need to handle their output files
in some way, perhaps by transferring them from the server to another computer.
Again, there are several options:

* [[Output file paradigms]]

Finally, you'll need to tell BOINC how to deal with
failures (e.g. if your app crashes on the client),
and how it should validate results.

* [[Failures and errors]]
