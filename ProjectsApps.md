# BOINC projects

A **BOINC project** is a server that distributes jobs.
Each project has a [master URL](ServerComponents#ThemasterURL), which

* identifies a web site that describes the project and shows its status.
* links to servers that distribute jobs and collect results.

The BOINC client (which runs on worker nodes)
can be "attached" to any number of projects.

Projects are independent; each one has its own applications,
databases and servers,
and is not affected by other projects.

Creating projects is relatively easy.
An organization can create multiple projects,
e.g. for Alpha and Beta testing of applications.

A project can run entirely on a single computer
(in fact, a computer can host multiple projects).
A project can also be spread across multiple computers,
so that it can handle large numbers of attached clients.

## The free-market model

BOINC was originally based on the idea that there would
be many projects,
and that they would compute for computing power
(i.e. for volunteers)
by generating mass-media publicity
and by creating an informative and compelling web site.
We call this the 'free market model'.

This worked well for well-supported projects like SETI@home,
Einstein@home, and World Community Grid.
But most scientists don't have the resources to do PR
or create web sites;
this has limited the adoption of BOINC.

## Science United

[Science United](https://scienceunited.org) is an
[account manager](https://boinc.berkeley.edu/wiki/Account_managers).
Volunteers can attach the BOINC client to
Science United rather than to individual projects.
They register (with Science United) the areas of science
they want to support.
Science United then dynamically directs their computing
resources to projects in these areas.

Science United eliminates the need for projects to do PR
or create web sites.
A new project working in an area (say, biomedicine)
can register with Science United,
and it will immediately get a share of the
computing power of volunteers who support biomedicine.

## BOINC Central

[BOINC Central](https://boinc.berkeley.edu/central) lets scientists
use volunteer computing without creating a BOINC project -
or indeed knowing anything about BOINC.
BOINC Central is a BOINC project that supports
widely-used science applications (currently Autodock Vina).
Academic researchers can submit batches of jobs
to these applications via a web interface.
