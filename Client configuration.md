*   [Configuration files](#Configuration-files)
    *   [Client configuration](#Client-configuration)
        *   [Options](#Options)
        *   [Logging flags](#Logging-flags)
    *   [Project-level configuration](#Project-level-configuration)
    *   [Branded-client configuration](#Branded-client-configuration)
*   [Command-line options](#Command-line-options)
    *   [Startup options](#Startup-options)
    *   [Debugging options](#Debugging-options)
*   [Environment variables](#environment-variables)

The BOINC client can be **configured** to control its behavior
and to produce more detailed log messages.
These messages appear in the [Event Log](Advanced_view#The_Event_Log_window) of the BOINC Manager;
they are also written to the file stdoutdae.txt (Windows) or to standard output (Unix).

There are three configuration mechanisms:

* XML configuration files.
* Command-line options (mainly for Unix).
* Environment variables (mainly for Unix).

Some parameters can be controlled using different mechanisms;
pick the one that's best for you.

**Note**: square brackets []() in examples indicate optional parts.
When using the example, delete the square brackets.

##  Configuration files

The configuration is read from: **cc_config.xml**, **nvc_config.xml**, and (for each project) **app_config.xml**.
If the file is absent, the default configuration is used.
To create or edit the file, use a text editor such as Notepad,
and save it in your [BOINC Data directory](BOINC_Data_directory) or project directory.

### Client configuration

The **cc_config.xml** file has the format:

    <cc_config>
    <options>
    [ ... ]
    </options>
    <log_flags>
    [ ... ]
    </log_flags>
    </cc_config>


#### Options

The <tt><options></tt> section contains settings that control the behavior of BOINC
(default values will be used for any options not specified):

<dl><dt>

**\<abort_jobs_on_exit>0|1</abort_jobs_on_exit>**
</dt>
<dd>
If 1, abort jobs and update projects when client exits. Useful on grids where disk gets wiped after each run.
</dd>
</dl>

<dl><dt>

**\<allow_multiple_clients>0|1</allow_multiple_clients>**
</dt>
<dd>
Allow multiple BOINC clients to run on a single host.  Each must run in a different data directory.
</dd>
</dl>

<dl><dt>

**\<allow_remote_gui_rpc>0|1</allow_remote_gui_rpc>**
</dt>
<dd>
If 1, allow GUI RPCs from any remote host (see [Controlling BOINC remotely](Controlling_BOINC_remotely)).
</dd>
</dl>

<dl><dt>

**\<alt_platform>platform_name</alt_platform>**
</dt>
<dd>
Specify an alternate platform name, to be included in scheduler requests. You can specify more than one.
</dd>
</dl>

<dl><dt>

**\<coproc>**
</dt>
<dd>
specify a coprocessor, such as an FPGA or a GPU not known to BOINC (i.e. not NVIDIA, AMD, or Intel).   The element has the form
</dd>
</dl>

    <coproc>
    <type>some_name</type>
    <count>1</count>
    [ <device_nums>0 2</device_nums> ]
    [ <peak_flops>1e10</peak_flops> ]
    [ <non_gpu/> ]
    </coproc><br>
**\<count>** in the number of coprocessor instances.
**\<device_nums>** is their device numbers (default 0, 1, ...).
**\<peak_flops>** is the peak FLOPS (or IOPS for integer processors) per instance.
If **\<non_gpu/>** is specified, the coprocessor is not treated as a GPU; e.g. "Suspend GPU" does not affect it.
You can use this in combination with the [Anonymous platform](Anonymous_platform) mechanism,
in which case the name given in **\<type>** must match that in the **\<coproc>** element in **app_info.xml**.
Or so projects can offer app versions that use the coprocessor, with an appropriate plan class specification.
The coprocessor description is passed in scheduler RPC requests.
Requires a client restart.
<dl><dt>

**\<device_name>NAME</device_name>**
</dt>
<dd>
use the given name to identify this computer on project web sites. Default: network domain name.
</dd>
</dl>

<dl><dt>

**\<disallow_attach>0|1</disallow_attach>**
</dt>
<dd>
If enabled, the client won't attach to new projects.
</dd>
</dl>

<dl><dt>

**\<dont_check_file_sizes>0|1</dont_check_file_sizes>**
</dt>
<dd>
Normally, the size of application and input files are compared with the project-supplied values after the files are downloaded, and just before starting an application. If this flag is set, this check is skipped. Use it if you need to modify files locally for some reason.
</dd>
</dl>

<dl><dt>

**\<dont_contact_ref_site>0|1</dont_contact_ref_site>**
</dt>
<dd>
To determine if a physical network connection exists, the client occasionally contacts a highly-available web site (google.com). If this flag is set, this behavior is suppressed.  This flag also suppresses a periodic fetch of a project list from boinc.berkeley.edu.
</dd>
</dl>

<dl><dt>

**\<dont_suspend_nci>0|1</dont_suspend_nci>**
</dt>
<dd>
If set, exempt non-CPU-intensive tasks from suspension in most cases.
</dd>
</dl>

<dl><dt>

**\<dont_use_vbox>0|1</dont_use_vbox>**
</dt>
<dd>
If set, don't run [VirtualBox](VirtualBox) jobs. Requires a client restart, but does not cancel already downloaded jobs.
</dd>
</dl>

<dl><dt>

**\<exclude_gpu>**
</dt>
<dd>
Don't use the given GPU for the given project.  **\<device_num>** specifies the number of the GPU to exclude (0..63). If not given, exclude all GPUs of the given type. **\<type>** is required if your computer has more than one type of GPU; otherwise it can be omitted. **\<app>** specifies the short name of an application (i.e. the **\<name>** element within the **\<app>** element in client_state.xml).  If specified, only tasks for that app are excluded.  You may include multiple **\<exclude_gpu>** elements. If you change GPU exclusions, you must restart the BOINC client for these changes to take effect. If you want to exclude the GPU use for all projects, look at the <ignore_ati_dev>, <ignore_nvidia_dev> and <ignore_intel_dev> options further down. Requires a client restart.
</dd>
</dl>


    <exclude_gpu>
    <url>project_URL</url>
    [<device_num>N</device_num>]
    [<type>NVIDIA|ATI|intel_gpu</type>]
    [<app>appname</app>]
    </exclude_gpu>

<dl><dt>

**\<exclusive_app>filename.exe</exclusive_app>**
</dt>
<dd>
BOINC will suspend computing whenever the executable is running (e.g., a game). Case is ignored in filenames. Multiple applications can be specified: place each <exclusive_app>filename.exe</exclusive_app> on a separate line.
</dd>
</dl>

<dl><dt>

**\<exclusive_gpu_app>important.exe</exclusive_gpu_app>**
</dt>
<dd>
BOINC will suspend use of GPUs whenever the executable is running.
</dd>
</dl>

<dl><dt>

**\<exit_before_start>0|1</exit_before_start>**
</dt>
<dd>
Exit just before starting a task.
</dd>
</dl>

<dl><dt>

**\<exit_when_idle>0|1</exit_when_idle>**
</dt>
<dd>
Exit when all tasks finished (see --exit_when_idle).
</dd>
</dl>

<dl><dt>

**\<fetch_minimal_work>0|1</fetch_minimal_work>**
</dt>
<dd>
Fetch one job per device (see --fetch_minimal_work).
</dd>
</dl>

<dl><dt>

**\<fetch_on_update>0|1</fetch_on_update>**
</dt>
<dd>
When updating a project, request work even if not highest priority project.
</dd>
</dl>

<dl><dt>

**\<force_auth>auth_method</force_auth>**
</dt>
<dd>
When authenticating against a proxy server use a specific authentication method.  Valid parameters are: <tt>basic</tt>, <tt>digest</tt>, <tt>gss-negotiate</tt>, <tt>ntlm</tt> (Setting of particular importance for World Community Grid to facilitate SSL/HTTPS communications)
</dd>
</dl>

<dl><dt>

**\<http_transfer_timeout>seconds</http_transfer_timeout>**
</dt>
<dd>
Abort HTTP transfers if idle for this many seconds; default 300.
</dd>
</dl>

<dl><dt>

**\<http_transfer_timeout_bps>bps</http_transfer_timeout_bps>**
</dt>
<dd>
An HTTP transfer is considered idle if its transfer rate is below this many bits per second.
</dd>
</dl>

<dl><dt>

**\<http_1_0>0|1</http_1_0>**
</dt>
<dd>
Set this flag to use HTTP 1.0 instead of 1.1 (this may be needed with some proxies).
</dd>
</dl>

<dl><dt>

**\<ignore_ati_dev>N</ignore_ati_dev>**
</dt>
<dd>
Ignore (don't use) a specific ATI GPU. You can ignore more than one. Requires a client restart.
</dd>
</dl>

<dl><dt>

**\<ignore_cuda_dev>N</ignore_cuda_dev>**
</dt>
<dd>
Ignore (don't use) a specific NVIDIA GPU. You can ignore more than one. Requires a client restart. Only used in 6.10.19 till 6.12.41.
</dd>
</dl>

<dl><dt>

**\<ignore_intel_dev>N</ignore_intel_dev>**
</dt>
<dd>
Ignore (don't use) a specific Intel GPU. Requires a client restart.
</dd>
</dl>

<dl><dt>

**\<ignore_nvidia_dev>N</ignore_nvidia_dev>**
</dt>
<dd>
Ignore (don't use) a specific NVIDIA GPU. You can ignore more than one. Replaces <ignore_cuda_dev/>. Requires a client restart.
</dd>
</dl>

&nbsp;&nbsp;&nbsp;**Example:** <code><ignore_nvidia_dev>0</ignore_nvidia_dev></code> will ignore the first NVIDIA GPU in the system.
<dl><dt>

**\<ignore_tty>path</ignore_tty>**
</dt>
<dd>
(Unix) Ignore TTY devices starting with 'path' in checking if the system is idle. By default, devices in /dev/tty*, /dev*, and /dev/pts/* are checked for activity.
</dd>
</dl>

<dl><dt>

**\<lower_client_priority>0|1</lower_client_priority>**
</dt>
<dd>
If set, run the client in a mode where its CPU, disk, and memory usage has lower priority than other processes. Requires a client restart.
</dd>
</dl>

<dl><dt>

**\<max_event_log_lines>N</max_event_log_lines>**
</dt>
<dd>
Maximum number of lines to display in BOINC Manager's Event Log window (default 2000, 0 means no limit).
</dd>
</dl>

<dl><dt>

**\<max_file_xfers>N</max_file_xfers>**
</dt>
<dd>
Maximum number of simultaneous file transfers (default 8).
</dd>
</dl>

<dl><dt>

**\<max_file_xfers_per_project>N</max_file_xfers_per_project>**
</dt>
<dd>
Maximum number of simultaneous file transfers per project (default 2).
</dd>
</dl>

<dl><dt>

**\<max_overdue_days>X</max_overdue_days>**
</dt>
<dd>
Abort jobs that are overdue by at least X days.
</dd>
</dl>

<dl><dt>

**\<max_stderr_file_size>N</max_stderr_file_size>**
</dt>
<dd>
Specify the maximum size of the standard error log file (stderrdae.txt); default is 2 MB.
</dd>
</dl>

<dl><dt>

**\<max_stdout_file_size>N</max_stdout_file_size>**
</dt>
<dd>
Specify the maximum size of the standard out log file (stdoutdae.txt); default is 2 MB.
</dd>
</dl>

&nbsp;&nbsp;&nbsp;Sample: <max_stdout_file_size>3145728</max_stdout_file_size> equals 3 MB.
&nbsp;&nbsp;&nbsp;NB: A Client restart may be needed to have changes take effect!
<dl><dt>

**\<max_tasks_reported>N</max_tasks_reported>**
</dt>
<dd>
Report at most N tasks per scheduler RPC.  Try N=1000 if your computer has lots of tasks to report and is having trouble completing a scheduler RPC.
</dd>
</dl>

<dl><dt>

**\<ncpus>N</ncpus>**
</dt>
<dd>
Act as if there were N CPUs; e.g. to simulate 2 CPUs on a machine that has only 1. Zero means use the actual number of CPUs.  Don't use this to limit CPU usage; use computing preferences instead.
</dd>
</dl>

<dl><dt>

**\<no_alt_platform>0|1</no_alt_platform>**
</dt>
<dd>
If enabled, the client will run applications only for its primary platform. For example, a Win64 machine will run only Win64 apps, and not Win32.
</dd>
</dl>

<dl><dt>

**\<no_gpus>0|1</no_gpus>**
</dt>
<dd>
If 1, don't use GPUs even if they're present. Requires a client restart.
</dd>
</dl>

<dl><dt>

**\<no_info_fetch>0|1</no_info_fetch>**
</dt>
<dd>
If enabled, this prevents downloading version info, updating project list and notices from BOINC server.
</dd>
</dl>

<dl><dt>

**\<no_opencl>0|1</no_opencl>**
</dt>
<dd>
If 1, don't use OpenCL. Requires a client restart.
</dd>
</dl>

<dl><dt>

**\<no_priority_change>0|1</no_priority_change>**
</dt>
<dd>
If 1, don't change priority of applications (run them at same priority as client).
</dd>
</dl>

<dl><dt>

**\<no_rdp_check>0|1</no_rdp_check>**
</dt>
<dd>
(Windows) if 1, allow GPU apps to run while using Remote Desktop Protocol (RDP).  This requires that you configure RDP as described here: https://knowledge.civilgeo.com/knowledge-base/enabling-gpu-rendering-for-microsoft-remote-desktop/
</dd>
</dl>

<dl><dt>

**\<os_random_only>0|1</os_random_only>**
</dt>
<dd>
If enabled, the client will use only OS-level functions to generate a random GUI RPC password, and will exit if these functions fail. Without this flag, if OS secure random functions aren't available, the client will fall back to a random-string generator based on time of day, free disk space, and other host-specific information.
</dd>
</dl>

<dl><dt>

**\<process_priority>N</process_priority>**, **\<process_priority_special>N</process_priority_special>**
</dt>
<dd>
The OS process priority at which tasks are run.  Values are 0 (lowest priority, the default), 1 (below normal), 2 (normal), 3 (high) and 4 (highest). 'Special' process priority is used for coprocessor (GPU) applications, wrapper applications, and non-compute-intensive applications, 'process priority' for all others. The two options can be used independently.
</dd>
</dl>

<dl><dt>

**\<proxy_info>**
</dt>
<dd>
Specify proxy settings.  The element has the following form:
</dd>
</dl>

    [ <http_server_name></http_server_name> ]
    [ <http_server_port>80</http_server_port> ]
    [ <http_user_name></http_user_name> ]
    [ <http_user_passwd></http_user_passwd> ]
    [ <socks_version>5</socks_version> ]
    [ <socks_server_name></socks_server_name> ]
    [ <socks_server_port>80</socks_server_port> ]
    [ <socks5_user_name></socks5_user_name> ]
    [ <socks5_user_passwd></socks5_user_passwd> ]
    [ <socks5_remote_dns>0|1</socks5_remote_dns> ] *
    [ <no_proxy>list of hostnames for which proxy not used</no_proxy> ]
    [ <no_autodetect>0|1</no_autodetect> ] *
<dl><dt>

**\<rec_half_life_days>X</rec_half_life_days>**
</dt>
<dd>
A project's scheduling priority is determined by its estimated credit in the last X days.  Default is 10; set it larger if you run long high-priority jobs.
</dd>
</dl>

<dl><dt>

**\<report_results_immediately>0|1</report_results_immediately>**
</dt>
<dd>
If 1, each job will be reported to the project server as soon as it's finished, with an inbuilt 60 second delay from completion of result upload. (normally it's deferred for up to one hour, so that several jobs can be reported in one request).  ''Using this option increases the load on project servers, and should generally be avoided''.  This is intended to be used only on computers whose disks are reformatted daily.
</dd>
</dl>

<dl><dt>

**\<run_apps_manually>0|1</run_apps_manually>**
</dt>
<dd>
This is for debugging apps. When running an app, the client will do everything except actually run the app, i.e. it will set up the slot dir, create the shared mem segment, etc. It will then continue as if the app were actually running, and you can then manually run your app under a debugger in the slot directory. Note: the client won't notice the termination of your app.
</dd>
</dl>

<dl><dt>

**\<save_stats_days>N</save_stats_days>**
</dt>
<dd>
How many days to save the per-project credit totals that are displayed in the Statistics tab of the BOINC Manager. Default is 30.
</dd>
</dl>

<dl><dt>

**\<simple_gui_only>0|1</simple_gui_only>**
</dt>
<dd>
If enabled, the BOINC Manager will display only the simple GUI.
</dd>
</dl>

<dl><dt>

**\<skip_cpu_benchmarks>0|1</skip_cpu_benchmarks>**
</dt>
<dd>
This will disable the periodic benchmark testing as well as block the 'run CPU benchmarks' from the manager menu.
</dd>
</dl>

<dl><dt>

**\<start_delay>nseconds</start_delay>**
</dt>
<dd>
Specify a number of seconds to delay running applications after client startup.
</dd>
</dl>

<dl><dt>

**\<suppress_net_info>0|1</suppress_net_info>**
</dt>
<dd>
If enabled, don't send this host's IP address and domain name to servers. Otherwise, this information is sent to, and stored on, servers. It is visible to you (but not other users) via the web.
</dd>
</dl>

<dl><dt>

**\<use_all_gpus>0|1</use_all_gpus>**
</dt>
<dd>
If 1, use all GPUs (otherwise only the most capable ones are used). Requires a client restart.
</dd>
</dl>

<dl><dt>

**\<use_certs>0|1</use_certs>**
</dt>
<dd>
Accept applications signed using X509 certificates, as well as those that have BOINC signatures.
</dd>
</dl>

<dl><dt>

**\<use_certs_only>0|1</use_certs_only>**
</dt>
<dd>
Accept only applications signed with X509 certificates.
</dd>
</dl>

<dl><dt>

**\<vbox_window>0|1</vbox_window>**
</dt>
<dd>
If enabled, launch [VirtualBox applications](VirtualBox) with an interactive console window. Otherwise, run them silently with VBoxHeadless.
</dd>
</dl>

<dl><dt>

**\<zero_debt>0|1</zero_debt>**
</dt>
<dd>
Resets inter-project debts. Intended to be applied one time, then tag set back to 0 before next client restart or reread of config file.  (**No longer used in BOINC 7**)
</dd>
</dl>


#### Logging flags

The BOINC client writes "log messages" describing what it's doing.
These are written to stdout, and to the BOINC Manager's "Event log".
There are many types of messages; you can select which types to show.

**NOTE**: beginning with version 7.4.26, the BOINC Manager has a dialog
for editing the logging options.
This may be easier than editing the config file.
Access this dialog by 
selecting ''Event Log Diagnostic Flags'' from the ''Advanced'' menu or 
by pressing ''CTRL+Shift+F'' simultaneously on the keyboard in either the Advanced 
View or the Simple View (''Command+Shift+F'' on a Macintosh.)

You can enable or disable each type in the <tt><log_flags></tt> section.
For example, to see messages about CPU scheduling, edit cc_config.xml so that it contains:
    <cc_config>
    <log_flags>
    <cpu_sched>1</cpu_sched>
    </log_flags>
    </cc_config>

If you edit the file while BOINC is running,
the changes will take effect only if you select the
**Advanced / Read config file** menu item.
(Note: some changes in the <options> section take effect only when you restart the BOINC client).

The flags within <tt><log_flags></tt> are used to selectively turn different types of messages on and off
(<tt><tag>0</tag></tt> for off, <tt><tag>1</tag></tt> for on).
The following messages are enabled by default:

<dl><dt>

**\<task>**
</dt>
<dd>
The start and completion of compute jobs (should get two messages per job).
</dd>
</dl>

<dl><dt>

**\<file_xfer>**
</dt>
<dd>
The start and completion of file transfers.
</dd>
</dl>

<dl><dt>

**\<sched_ops>**
</dt>
<dd>
Connections with scheduling servers.
</dd>
</dl>


The following messages are disabled by default
(typically they generate lots of output, and are used for debugging):

<dl><dt>

**\<app_msg_receive>**
</dt>
<dd>
Shared-memory messages received from applications.
</dd>
</dl>

<dl><dt>

**\<app_msg_send>**
</dt>
<dd>
Shared-memory messages sent to applications.
</dd>
</dl>

<dl><dt>

**\<async_file_debug>**
</dt>
<dd>
Asynchronous copy and checksum of large (> 10 MB) files.
</dd>
</dl>

<dl><dt>

**\<benchmark_debug>**
</dt>
<dd>
Debugging information about CPU benchmarks.
</dd>
</dl>

<dl><dt>

**\<checkpoint_debug>**
</dt>
<dd>
Show when applications checkpoint.
</dd>
</dl>

<dl><dt>

**\<coproc_debug>**
</dt>
<dd>
Show details of coprocessor (GPU) scheduling.
</dd>
</dl>

<dl><dt>

**\<cpu_sched>**
</dt>
<dd>
CPU scheduler actions (preemption and resumption).
</dd>
</dl>

<dl><dt>

**\<cpu_sched_debug>**
</dt>
<dd>
Explain CPU scheduler decisions.
</dd>
</dl>

<dl><dt>

**\<cpu_sched_status>**
</dt>
<dd>
Show what tasks are running.
</dd>
</dl>

<dl><dt>

**\<dcf_debug>**
</dt>
<dd>
For seeing changes in DCF.
</dd>
</dl>

<dl><dt>

**\<disk_usage_debug>**
</dt>
<dd>
Show disk usage info.
</dd>
</dl>

<dl><dt>

**\<file_xfer_debug>**
</dt>
<dd>
Show completion status of file transfers.
</dd>
</dl>

<dl><dt>

**\<gui_rpc_debug>**
</dt>
<dd>
Debugging information about GUI RPC operations.
</dd>
</dl>

<dl><dt>

**\<http_debug>**
</dt>
<dd>
Debugging information about HTTP operations.
</dd>
</dl>

<dl><dt>

**\<http_xfer_debug>**
</dt>
<dd>
Debugging information about network communication.
</dd>
</dl>

<dl><dt>

**\<mem_usage_debug>**
</dt>
<dd>
Application memory usage.
</dd>
</dl>

<dl><dt>

**\<network_status_debug>**
</dt>
<dd>
Network status (whether need physical connection).
</dd>
</dl>

<dl><dt>

**\<priority_debug>**
</dt>
<dd>
Changes to project scheduling priority.
</dd>
</dl>

<dl><dt>

**\<poll_debug>**
</dt>
<dd>
Show what poll functions do.
</dd>
</dl>

<dl><dt>

**\<proxy_debug>**
</dt>
<dd>
Debugging information about HTTP proxy operations.
</dd>
</dl>

<dl><dt>

**\<rr_simulation>**
</dt>
<dd>
Results of the round-robin simulation used by CPU scheduler and work-fetch.
</dd>
</dl>

<dl><dt>

**\<sched_op_debug>**
</dt>
<dd>
Details of scheduler RPCs; also shows deferral intervals and other low info.
</dd>
</dl>

<dl><dt>

**\<scrsave_debug>**
</dt>
<dd>
Debugging information about the screen saver.
</dd>
</dl>

<dl><dt>

**\<slot_debug>**
</dt>
<dd>
Prints messages about allocation of slots, creating/removing files in slot dirs.
</dd>
</dl>

<dl><dt>

**\<state_debug>**
</dt>
<dd>
Show summary of client state after scheduler RPC and garbage collection
</dd>
</dl>

<dl><dt>

**\<statefile_debug>**
</dt>
<dd>
Show when and why state file is written.
</dd>
</dl>

<dl><dt>

**\<suspend_debug>**
</dt>
<dd>
Show details of processing and network suspend/resume.
</dd>
</dl>

<dl><dt>

**\<task_debug>**
</dt>
<dd>
Low-level details of process start/end (status codes, PIDs etc.), and when applications checkpoint.
</dd>
</dl>

<dl><dt>

**\<time_debug>**
</dt>
<dd>
Updates to on_frac, active_frac, connected_frac.
</dd>
</dl>

<dl><dt>

**\<trickle_debug>**
</dt>
<dd>
Details of trickles.
</dd>
</dl>

<dl><dt>

**\<unparsed_xml>**
</dt>
<dd>
Show any unparsed XML.
</dd>
</dl>

<dl><dt>

**\<work_fetch_debug>**
</dt>
<dd>
Work fetch policy decisions.
</dd>
</dl>

### Project-level configuration

This mechanism allows you to specify scheduling parameters for specific applications
or app versions.
It is available with **7.0.40+** client versions.

To do this, create an ASCII file **app_config.xml** in the project's directory,
e.g. when the project is SETI@home: {BOINC Data directory}\projects\setiathome.berkeley.edu.

Use the following format:

    <app_config>
    [<app>
    <name>Application_Name</name>
    <max_concurrent>1</max_concurrent>
    [<report_results_immediately/>]
    [<fraction_done_exact/>]
    <gpu_versions>
    <gpu_usage>.5</gpu_usage>
    <cpu_usage>.4</cpu_usage>
    </gpu_versions>
    </app>]
    ...
    [<app_version>
    <app_name>Application_Name</app_name>
    [<plan_class>mt</plan_class>]
    [<avg_ncpus>x</avg_ncpus>]
    [<ngpus>x</ngpus>]
    [<cmdline>--nthreads 7</cmdline>]
    </app_version>]
    ...
    [<project_max_concurrent>N</project_max_concurrent>]
    [<report_results_immediately/>]
    </app_config>

All the tags use lowercase characters.<br>
Both the <name> and <app_name> containers ''may'' contain uppercase characters for the application name.

**Note:** The sections in square brackets are optional. When you want to use any, remove the square brackets.<br>

Each **\<app>** element specifies parameters for a given application:

<dl><dt>

name
</dt>
<dd>
short name of the application as found in the corresponding <name>xxxxx</name> tags in your client_state.xml file.  <!--"uppercase" is a server example: this is a user page.-->
</dd>
</dl>

&nbsp;&nbsp;&nbsp; The application name can also be found using the <sched_op_debug> logging flag: a new task shows "Starting task task_name using **Application_Name** ..."
<dl><dt>

max_concurrent
</dt>
<dd>
The maximum number of tasks of this application to run at a given time.
</dd>
</dl>

<dl><dt>

fraction_done_exact
</dt>
<dd>
if set, base estimates of remaining time solely on the fraction done reported by the app.
</dd>
</dl>

<dl><dt>

gpu_usage
</dt>
<dd>
The number of GPU instances (possibly fractional) used by GPU versions of this app.  For example, .5 means that two jobs of this application can run at once on a single GPU.
</dd>
</dl>

<dl><dt>

cpu_usage
</dt>
<dd>
The number of CPU instances (possibly fractional) used by GPU versions of this app.
</dd>
</dl>

Each **\<app_version>** element specifies parameters for a given app version; it overrides **\<app>**.

<dl><dt>

app_name
</dt>
<dd>
the short name of the application.
</dd>
</dl>

<dl><dt>

plan_class
</dt>
<dd>
the plan class of the app version.
</dd>
</dl>

<dl><dt>

avg_ncpus
</dt>
<dd>
the number of CPU instances (possibly fractional) used by the app version.
</dd>
</dl>

<dl><dt>

ngpus
</dt>
<dd>
the number of GPU instances (possibly fractional) used by the app version.
</dd>
</dl>

<dl><dt>

cmdline
</dt>
<dd>
command-line parameters to pass to the program.
</dd>
</dl>


<dl><dt>

project_max_concurrent
</dt>
<dd>
A limit on the number of running jobs for this project.
</dd>
</dl>

<dl><dt>

report_results_immediately
</dt>
<dd>
If set, report this project's completed tasks immediately.
</dd>
</dl>


If you remove **app_config.xml**, or one of its entries, you must reset the project in order to restore the proper values.

###  Branded-client configuration

The **nvc_config.xml** file contains up to four tags.
This file is used mainly by ''branded'' clients to set special values used to determine and report whether there is a newer version available for download.

''Branded'' clients are custom builds of BOINC, usually distributed by [Account_managers](Account_managers) or projects.
''Branded'' builds usually also have an associated custom skin (see [Creating_a_skin_for_the_BOINC_Manager](Creating_a_skin_for_the_BOINC_Manager).)

The  **nvc_config.xml** file has the following format:
    <nvc_config>
    [ ... ]
    </nvc_config>

Changes to this file take effect only when you restart the BOINC client.

It can contain one or more of the following settings.
(Prior to BOINC version 7.14, these tags (except <client_new_version_name>) were included in the ''options'' section of the **cc_config.xml** file.)
<dl><dt>

**\<client_download_url>URL</client_download_url>**
</dt>
<dd>
The URL the user should visit to download the new client.  Default is **http://boinc.berkeley.edu/download_all.php**.
</dd>
</dl>

<dl><dt>

**\<client_version_check_url>URL</client_version_check_url>**
</dt>
<dd>
The URL to go to for XML list of client version.  Default is **http://boinc.berkeley.edu/download_all.php?xml=1**.
</dd>
</dl>

<dl><dt>

**\<client_new_version_name>NAME</client_new_version_name>**
</dt>
<dd>
The branded name of the client installer.  Default is **BOINC**.
</dd>
</dl>

<dl><dt>

**\<network_test_url>URL</network_test_url>**
</dt>
<dd>
The URL to use when checking network connectivity; default is **http://www.google.com/**.
</dd>
</dl>


## Command-line options
The BOINC client has the following command-line options.
More detailed control, and the ability to interact with a running client, is provided by the [boinccmd tool](boinccmd_tool).

<dl><dt>

--abort_jobs_on_exit
</dt>
<dd>
Abort jobs and update projects when client exits.  Useful on grids where client is wiped after each run.
</dd>
</dl>

<dl><dt>

--allow_multiple_clients
</dt>
<dd>
Allow multiple BOINC clients to run concurrently on a single host. If set, you must run each BOINC client in a separate BOINC data directory (if you run multiple clients in the same directory, this will not be detected, and mayhem will ensue).
</dd>
</dl>

<dl><dt>

--allow_remote_gui_rpc
</dt>
<dd>
Allow GUI RPCs from remote hosts.
</dd>
</dl>

<dl><dt>

--check_all_logins
</dt>
<dd>
(Unix) If 'run if user active' preference is off, check for input activity on all current logins; default is to check only local mouse/keyboard
</dd>
</dl>

<dl><dt>

--daemon
</dt>
<dd>
Linux: detach from controlling terminal; Windows: run as service.
</dd>
</dl>

<dl><dt>

--detach_console
</dt>
<dd>
Detach from console (Windows only; Linux equivalent is --daemon, see above).
</dd>
</dl>

<dl><dt>

--dir abs_path
</dt>
<dd>
Use the given directory as BOINC home.
</dd>
</dl>

<dl><dt>

--exit_when_idle
</dt>
<dd>
Exit when there are no more tasks, and report completed tasks immediately. Typically used in combination with --fetch_minimal_work.
</dd>
</dl>

<dl><dt>

--fetch_minimal_work
</dt>
<dd>
Fetch only enough jobs to use all device instances (CPU, GPU).  Used with --exit_when_idle, the client will use all devices (possibly with a single multicore job), then exit when this initial set of jobs is completed.
</dd>
</dl>

<dl><dt>

--get_daily_xfer_history
</dt>
<dd>
Shows network traffic history.
</dd>
</dl>

<dl><dt>

--gui_rpc_port N
</dt>
<dd>
Specify port for GUI RPCs.
</dd>
</dl>

<dl><dt>

--help
</dt>
<dd>
Show client options.
</dd>
</dl>

<dl><dt>

--no_gui_rpc
</dt>
<dd>
Don't allow GUI RPCs. Consequently the client cannot be controlled by external tools like GUIs (boincmgr etc.) or the console command tool (boinccmd).
</dd>
</dl>

<dl><dt>

--no_gpus
</dt>
<dd>
Don't use GPUs.
</dd>
</dl>

<dl><dt>

--no_info_fetch
</dt>
<dd>
Prevents downloading version info, updating project list and notices from BOINC server.
</dd>
</dl>

<dl><dt>

--no_priority_change
</dt>
<dd>
Don't change priority of applications (run them at same priority as client).
</dd>
</dl>

<dl><dt>

--redirectio
</dt>
<dd>
redirect stdout and stderr to log files instead of terminal window.
</dd>
</dl>

<dl><dt>

--run_cpu_benchmarks
</dt>
<dd>
Run CPU benchmarks. Do this if you have modified your computer's hardware.
</dd>
</dl>

<dl><dt>

--show_projects
</dt>
<dd>
Print a list of projects to which this computer is attached.
</dd>
</dl>

<dl><dt>

--start_delay N
</dt>
<dd>
Specify a number of seconds to delay running apps after client startup.
</dd>
</dl>

<dl><dt>

--suppress_net_info
</dt>
<dd>
Don't send IP address and domain name to servers.
</dd>
</dl>

<dl><dt>

--version
</dt>
<dd>
Show client version.
</dd>
</dl>


####  Startup options

The following options cause the client to perform an action on startup.
NOTE: these will fail if there's already a client running on this host.
To control a running client, use the [boinccmd tool](boinccmd_tool).

<dl><dt>

--attach_project URL account_key
</dt>
<dd>
Attach this computer to a project.  The account (which must already exist) is specified by account_key. Use --passw password (the password from gui_rpc_auth.cfg) on Linux and MacOS versions as well.
</dd>
</dl>

<dl><dt>

--detach_project URL
</dt>
<dd>
Detach this computer from a project.
</dd>
</dl>

<dl><dt>

--reset_project URL
</dt>
<dd>
Clear pending work for a project. Use this if there is a problem that is preventing your computer from working.
</dd>
</dl>

<dl><dt>

--update_prefs URL
</dt>
<dd>
Contact a project's server to obtain new preferences. This will also report completed results and get new work if needed.
</dd>
</dl>


#### Debugging options
The following command-line options are for debugging:

<dl><dt>

--app_test filename
</dt>
<dd>
run the given executable in a special slot directory (slots/app_test).
</dd>
</dl>

<dl><dt>

--exit_after_app_start N
</dt>
<dd>
Exit about N seconds after first application starts.
</dd>
</dl>

<dl><dt>

--exit_after_finish
</dt>
<dd>
Exit just after finishing any job (use this to check the contents of slot directories).
</dd>
</dl>

<dl><dt>

--exit_before_start
</dt>
<dd>
Exit just before starting any job (use this to check the contents of slot directories).
</dd>
</dl>

<dl><dt>

--file_xfer_giveup_period N
</dt>
<dd>
Specify giveup period for file transfers
</dd>
</dl>

<dl><dt>

--skip_cpu_benchmarks
</dt>
<dd>
Don't run CPU benchmarks
</dd>
</dl>

<dl><dt>

--stderr_head
</dt>
<dd>
report the first 64KB (rather than last 64KB) of job stderr to server.
</dd>
</dl>


##  Environment variables 

<dl><dt>

HTTP_PROXY
</dt>
<dd>
URL of HTTP proxy.
</dd>
</dl>

<dl><dt>

HTTP_USER_NAME
</dt>
<dd>
User name for proxy authentication.
</dd>
</dl>

<dl><dt>

HTTP_USER_PASSWD
</dt>
<dd>
Password for proxy authentication.
</dd>
</dl>

<dl><dt>

SOCKS4_SERVER
</dt>
<dd>
URL of SOCKS 4 server.
</dd>
</dl>

<dl><dt>

SOCKS5_SERVER
</dt>
<dd>
URL of SOCKS 5 server.
</dd>
</dl>

<dl><dt>

SOCKS5_USER
</dt>
<dd>
User name for SOCKS authentication.
</dd>
</dl>

<dl><dt>

SOCKS5_PASSWD
</dt>
<dd>
Password for SOCKS authentication.
</dd>
</dl>

