## Instructions
To download a given release:
```
git clone https://github.com/BOINC/boinc.git
cd boinc
git checkout tags/server_release/1.6/1.6.3 -b server_release/1.6.3
```
The code can then be built as described [here](Building-boinc-on-unix). 
```
./_autosetup
./configure --disable-client --disable-manager
make
```
To set up a new BOINC server, please follow the [guide](Computing-with-boinc).

An existing BOINC server can be upgraded with the [upgrade tool](upgrading-server-software).

## Version 1.6.3

(10 Nov 2026)

* Scheduler: fix SQL injection and buffer overrun vulnerabilities.

* Web:
    * fix SQL injection, XSS, and CSRF vulnerabilities
    * in script for downloading output files, accept auth in either URL or cookie
    * if admin, show project start/stop button in server status page
    * allow project to show extra info on result detail page
    * if NO_VALIDATE is set, don't show validation state
    * if we don't know CPU type, show both x64 and ARM options for download button.
    * fix issues from new versions of PHP (8.x) and MySQL (15.x)
    * Minimum PHP version is now 7.3.

* Require OpenSSL 3.0+; update crypt programs accordingly

* Web, DB, transitioner, validator, scheduler:
speed up display of large batches by maintaining jobs counts in batch record.

* Unix build: fix --enable-debug

* Plan classes
    * Add item to distinguish old (GCN) from new (RDNA) AMD GPUs
    * Add `apple_gpu_1` to XML: Apple GPU with Metal version at least 1

* Allow running CLI scripts (e.g. `update`) when `stop_web` is present

* Use utf8mb4 char set for all database tables.
This means that e.g. people can use emojis in their message-board posts.

* Add `<gpu_type_regex>` option in plan class XML spec.
Lets you have OpenCL apps for Adreno or Mali integrated GPUs
(or for specific models).

* In the PHP code, parse the project config file (project.xml)
with simplexml rather than our own ad-hoc parser.
This may reveal XML syntax errors in the file.

In your web config file (html/project/project.inc) you'll need to replace
```
$master_url = parse_config(get_config(), "<master_url>");
```
with
```
$master_url = project_config_val("master_url");
```
And in your main page (html/user/index.php) you'll need to replace
```
$config = get_config();
$no_web_account_creation = parse_bool($config, "no_web_account_creation");
$project_id = parse_config($config, "<project_id>");
```
with
```
$no_web_account_creation = project_config_bool("no_web_account_creation");
$project_id = project_config_val("project_id");
```

## Version 1.6.2

(12 Jun 2026)

New features:

* Require login for pages to reduce the links visible to robots, and thereby reduce the load on the web server.
    *  Two new flags in html/project/project.inc, REQUIRE_LOGIN and REQUIRE_LOGIN_FORUM.
    *  The flags default to true.

## Version 1.6.1

New features:

* [BOINC Universal Docker App](BUDA-overview) (BUDA): support for running
Linux apps (Intel or ARM) in Docker containers.
This is integrated with [client](Client-release-notes) and [docker_wrapper](Docker-wrapper-release-notes) changes.
    * [Web-based job submission](BUDA-job-submission) for BUDA apps.
    * [Access control](BUDA-setup) for BUDA.
    * Scheduler-level support for GPU apps in containers.

* Web-based monitoring of job batches.
    * View batches in various states (in progress, completed, aborted).
    * Abort or retire batches.
    * Drill down to view jobs and instances.
    * View or download output files.


* Support for [accelerated batch completion](Batch-acceleration).
This boosts the priority of the last few jobs in a batch
(and creates new instances in some cases)
and runs these on hosts with low turnaround time.
This completes batches faster.

* Add [script to automatically retire completed batches](batch-auto-retire),
and to notify job submitters by email.

Bug fixes:

* Fix a bug that cause DB updates to fail in [`upgrade`](upgrading-server-software).

## version 1.4.3

* Support Apple GPUs
* Add 'strict memory bound' project config flag
* Script-based validator/assimilator
    * handle transient errors appropriately
    * optionally pass batch ID
* Plan-class support
    * for WSL apps
    * for Metal aps
    * min glibc version
* Allow > 1 read-only DB replica
* Vboxwrapper
    * option to link to slot and project dirs (no 'shared')
    * add script for resolving soft links
    * support sporadic apps (wrapper too)
* Forums
    * when create thread or post, add option for subscribing
    * allow multiple unsubscribe
    * allow subscription to a forum
    * when quote a post, show sender and date
* Web
    * if send PM to multiple users, separate names with newline rather than comma
    * don't allow blocking PMs from a moderator or admin
    * cosmetic improvements
    * make it work with 8.2 (no dynamic properties)
    * fix permission logic.  Moderators can't create other moderators.
    * if email addr flagged by stopforumspam.com, say so.
    * Server status page: show state of remote schedulers correctly
    * don't show PHP errors by default
    * option to use Unix 'mail' program to send emails
* Add ops script to look for botnets
* update_versions: keep going even if find bad directory
* Remote job submission:
    * add improved Python API binding
    * let submitters run jobs on their own computers
    * improve interface for getting output files
* Add option for requiring unique user names
* API
    * add support for sporadic applications

## version 1.4.2 (Jan 2023)

* Support not-in-use computing prefs

Details:  https://github.com/BOINC/boinc/releases/tag/server_release/1.4/1.4.2

## version 1.4.1 (Dec 2022)

* Support Python3
* Fix PHP 8 warnings

Details:  https://github.com/BOINC/boinc/releases/tag/server_release%2F1.4%2F1.4.1
