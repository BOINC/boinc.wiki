# Computing with BOINC

BOINC is a platform for distributed **high throughput computing**,
i.e. large numbers of independent compute-intensive jobs,
where there performance goal is high rate of job completion
rather than low turnaround time of individual jobs.
It also offers low-level mechanisms for distributed data storage.
BOINC has a client/server architecture:
the **server** distributes jobs,
while the **client** runs on worker nodes, which execute jobs.

BOINC can be used in two ways, depending on where the worker nodes come from:

* In [volunteer computing](VolunteerComputing),
  the worker nodes are consumer devices (desktop and laptop computers,
  tablets, smartphones) volunteered by their owners.
  BOINC [addresses the various challenges](BoincIntro) inherent in this environment
  (heterogeneity, host churn and unreliability, scale, security, and so on).
 There are a number of volunteer-computing **BOINC projects**
 such as Einstein@home, LHC@home, World Community Grid, and so on.
 The BOINC client can be "attached" to one or many of these;
 it processes jobs for the projects to which it is attached.

* BOINC can also be used for [in-house computing](DesktopGrid) within an organization (e.g. a company).
  In this case case the worker nodes are
  cluster nodes or other organizational computers,
  and they are attached to the organization's server.

BOINC can run all existing HTC applications,
including those that use GPUs and/or multiple CPU cores.
It can use virtual machines to run existing Linux applications on Windows and Mac worker nodes.

BOINC provides mechanisms for job submission and control, designed for performance at scale.
However, it can also be used as a back end for existing
job-submission systems such as HTCondor; details are [here](GridIntegration).

BOINC is distributed under the LGPL v3 open-source license.
It can be used for any purpose (academic, commercial, or private)
and can be used with applications that are not open-source.

## Cost comparison

BOINC was created to provide scientists with big computing power at a small cost.
Suppose you need, say, 100 TeraFLOPS for 1 year.
Here are some ways you can get it:

### **Use Amazon's Elastic Computing Cloud: $175 Million**
Based on $0.10 per node/hour.
### **Build a cluster: $12.4 Million**
This includes power and air-conditioning infrastructure, network hardware, computing hardware, storage, electricity, and sysadmin personnel.
### **Use BOINC: $125,000**
Based on the average throughput and budget of the 6 largest volunteer computing projects.

It takes (very roughly) three man-months to create a BOINC project:
one month of an experienced sys admin, one month of a programmer, and one month of a web developer.
Once the project is running, budget a 50% FTE (mostly system admin) to maintain it.
In terms of hardware, you'll need a mid-range server computer and a fast connection to the commercial Internet.

## Getting started

To compute using BOINC, you'll need to set up a BOINC server
and configure your applications to run under BOINC.
Technical documentation is [here](ProjectMain).

If you're doing in-house computing,
install the BOINC client on your worker nodes, and you're done.
This is detailed [here](DesktopGrid).

In the volunteer computing case, you'll need to get clients to attach to your server.
There are several ways to do this:

* Create a public-facing web site for your project.
 Announce it and publicize it using whatever channels are available to you:
 mass media, social media, newletters, paid advertising, etc.

* [Contact us](ProjectPeople) and ask to have your project listed by BOINC.
 You'll be asked to demonstrate that a) your project is doing
 what you claim it is, and b) you're following a set of security practices.
 Your project will then a) be announced on the BOINC web site news column,
 b) be listed on the BOINC web site, and
 c) appear in the list of projects shown in the BOINC client GUI.

* [Contact us](ProjectPeople) and ask to have your project
 included in [Science United](https://scienceunited.org),
 a framework in which volunteers sign up for science areas instead of projects.
 You'll need to tell us what types of research your project is doing,
 and then you'll automatically get computing power from volunteers
 who have registered an interest in those areas.
 This has the advantage that you don't have to create a public-facing web site or do any publicity.
 In addition, you can ask to be included in Science United even before you've created your project.
 At that point we can tell you roughly how much computer power you'll get,
 and you can decide whether this justifies the investment in creating a project.

These approaches are not mutually exclusive; you can do any or all of them.

## Organizational options

The volunteer computing projects using BOINC vary in terms of their
organizational structure and the set of scientists they serve.
Examples include:

* Research group.
 The project is operated by a single research group,
 and serves the members of that group.
 Examples include SETI@home, Rosetta@home, and Einstein@home.

* Application-centered research community.
 The project is operated by a single research group,
 but serves a broader community in that science area.
 Examples: Climateprediction.net,
 which is based at Oxford but collaborates with
 projects around the world.
 Mindmodeling.org serves researchers from about 20 universities who use the same application (the ACT-R cognitive modeling system).

* Science Gateway.
 The project is operated by a **science gateway**,
 i.e. a web site that serves a particular scientific community,
 and that provides HTC as well as other functions.
 An example (in progress) is nanoHUB.

* Institutional umbrella project.
 The project is operated by an organization (university or research lab),
 and serves the researchers in that organization.
 For example, LHC@home servers multiple groups at CERN.
 An academic example (no longer operating) is the University of Westminster in London.
 This idea is elaborated on [here](VirtualCampusSupercomputerCenter).

* HPC provider.
 The project is operated by an HPC provider such as a supercomputing center.
 It processes the provider's HTC jobs
 (i.e. the jobs that don't actually need a supercomputer),
 and serves the provider's clients that have HTC workloads.
 An example (in progress) is Texas Advanced Computing Center (TACC).

There are several advantages in having BOINC projects that are high
in the organizational hierarchy, and that serve many scientists:

* The cost of maintaining a BOINC project is roughly constant,
  regardless of its size.
  For large projects, the cost per scientist is lower.

* Publicity options: high-level organizational entities typically have
  existing publicity mechanisms (e.g. alumni magazines, newsletters, etc.)
  that can be leveraged to recruit volunteers.

* Longevity: the duration of one scientist's need for HTC is generally shorter
  than that of a group of scientists.
  There are benefits in having a project last a long time
  (e.g. amortizing the startup cost).

* Continuity: similarly, one scientist's computing workload may
  be sporadic, while that of a group of scientists is more continuous.
  Some volunteers prefer projects with continuous workloads.

So if you're thinking about using BOINC,
consider the possible scope of your project.
