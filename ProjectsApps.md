# BOINC projects

A **BOINC project** is a server that distributes jobs.
Each project has a [master URL](ServerComponents#ThemasterURL), which

* identifies a web site that describes the project and shows its status.
* identifies servers that distribute jobs and collect results.

Volunteers can create "accounts" on projects.
The BOINC client (which runs on worker nodes)
can be "attached" to accounts on any number of projects.

<img src=https://github.com/BOINC/boinc/blob/master/doc/attach.jpg width=600>

Projects are independent; each one has its own applications,
databases and servers,
and is not affected by other projects.

The BOINC project itself operates a web site, https://boinc.berkeley.edu.
The BOINC client periodically contacts this server to obtain
* A list of approved projects
* News of updates to the client software.

Creating projects is relatively easy.
An organization can create multiple projects,
e.g. for testing new applications.
A project can run entirely on a single computer
(in fact, a computer can host multiple projects).
A project can also be spread across multiple computers,
so that it can handle large numbers of attached clients.

## Account managers and Science United

The original thinking was that there would be many projects,
competing for computing power (i.e. volunteers) by generating
mass-media publicity and creating compelling web sites.
In practice, the need to attract volunteers has been a major
obstacle to the creation of new projects.

To remedy this, we created
[Science United](https://scienceunited.org) (SU).

<img src=https://github.com/BOINC/boinc/blob/master/doc/acct_mgr.jpg width=600>

SU is an example of an
[account manager](https://boinc.berkeley.edu/wiki/Account_managers).
Volunteers can attach the BOINC client to
SU rather than to individual projects.
They register (with SU) the areas of science they want to support.
SU then dynamically directs their computing
resources to projects in these areas.

SU eliminates the need for projects to do PR or create web sites.
A new project working in an area (say, biomedicine)
can register with Science United,
and it will immediately get a share of the
computing power of volunteers who support biomedicine.

## BOINC Central

[BOINC Central](https://boinc.berkeley.edu/central) takes this
one step further.
It lets scientists use volunteer computing without creating a BOINC project -
or indeed knowing anything about BOINC.
BOINC Central is a BOINC project that supports
widely-used science applications (currently Autodock Vina).
Academic researchers can submit batches of jobs
to these applications via a web interface.
