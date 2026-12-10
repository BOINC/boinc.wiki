The Docker wrapper is used for [[Docker apps]].

The current version is [25](https://github.com/BOINC/boinc/releases/tag/dockerwrapper%2F25).
Executables for various platforms are here:

https://github.com/BOINC/boinc/releases/tag/dockerwrapper%2F25

## Release notes

### Version 26

* Add a boolean option `use_fuse` to the config file.
Enables the use of FUSE (Filesystem in Userspace) in the container.

### Version 25

* Fix bug that cause container restart if using CPU throttling.
* If pause commands fails, don't error out.

### Version 24

* Always mount the slot directory at `/app`,
and mount the project directory (read-only) at `/project`.
Remove these from config file.
* Remove `mounts` from the config file.
* Enable GPUs if app_init_data.xml says so.

### Version 23

* pass HTTP and SOCKS proxy info to container in env vars

### Version 22

* The 'build' command generally needs network access.
Detect if the network is suspended (in Activities or time-of-day prefs)
or if no network connection exists.
Wait for these conditions to end, then retry the command.
(Previously, the job would fail).
 
* by default, don't log periodic commands (ps and stats).
To log these put `verbose = 2` in job.toml.

* redirect stderr of Docker commands to stderr so we see errors

### Version 18

* docker wrapper: fix CPU time accounting

### Version 17

* Fixed bug in detection of container state at startup. If container is paused, unpause it rather than restarting.

### Version 16

* Windows: Run as 'root' when using boinc-buda-runner WSL images version 4 and higher

### Version 15

* Mac: Improved podman detection

### Version 14

* Windows: fix an issue when wrong user (root) was used when running podman/docker tasks on `boinc-buda-runner` WSL image

### Version 13

* Mac: get CPU time and mem usage correctly

### Version 7

* Mac/Linux: if no Docker is specified in `app_init_data.xml`,
print error and exit.
This can happen is the Docker plan class is not configured on the server.

* Support multithread apps.
Use a plan class like `docker_mt`.

### Version 6 (12 June 2025)

* Read fraction done from a file `fraction_done` and report to client.

* Mac/podman: set env vars to use podman/ dir in BOINC data directory.

### Version 4 (16 May 2025)

* If main program exits nonzero, report that as BOINC error.

### Version 3 (29 Mar 2025)

* Initial version.
