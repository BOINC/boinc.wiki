
The program **<tt>boinccmd</tt>
provides a command-line interface to a running [BOINC client](BOINC_Client),
local or remote.
This is an alternative to the BOINC Manager, e.g. on systems with no graphics display.

The usage of <tt>boinccmd</tt> is:


If you run boinccmd in the same directory as the BOINC client,
you don't need to supply either a host name or a password.

Otherwise you need to supply (as password) the string stored in the file
If you run boinccmd remotely you also need to
[configure the client to accept remote control](Controlling_BOINC_remotely).

  *hostname** can be a domain name, an IPv4 address, or an IPv6 address.
If the client uses a non-default GUI RPC port,
you can specify it as **hostname:port**, **IPv4_addr:port**, or **IPv6_addr:port**.

If you use the bash shell, you may find this [command completion script](BashCommandCompletion) useful.

## Account query and attach 
; --lookup_account URL email password: Look up account on the given project, and if present print the account key.<dl><dt>

--lookup_account URL email password
</dt>
<dd>
Look up account on the given project, and if present print the account key.
</dd>
</dl>

; --create_account URL email password name: Create account with the given email address, password, and user name.<dl><dt>

--create_account URL email password name
</dt>
<dd>
Create account with the given email address, password, and user name.
</dd>
</dl>

; --project_attach URL account_key: Attach to an account<dl><dt>

--project_attach URL account_key
</dt>
<dd>
Attach to an account
</dd>
</dl>


## Account manager operations 
; --acct_mgr info: show current account manager info. {{New in|7.10}}<dl><dt>

--acct_mgr info
</dt>
<dd>
show current account manager info. {{New in|7.10}}
</dd>
</dl>

; --acct_mgr attach URL email password: attach to an account manager. {{New in|7.10}}<dl><dt>

--acct_mgr attach URL email password
</dt>
<dd>
attach to an account manager. {{New in|7.10}}
</dd>
</dl>

; --acct_mgr sync: synchronize with (via an RPC) the current account manager. {{New in|7.10}}<dl><dt>

--acct_mgr sync
</dt>
<dd>
synchronize with (via an RPC) the current account manager. {{New in|7.10}}
</dd>
</dl>

; --acct_mgr detach: detach from the current account manager. {{New in|7.10}}<dl><dt>

--acct_mgr detach
</dt>
<dd>
detach from the current account manager. {{New in|7.10}}
</dd>
</dl>

; --join_acct_mgr URL name password: same as "--acct_mgr attach".<dl><dt>

--join_acct_mgr URL name password
</dt>
<dd>
same as "--acct_mgr attach".
</dd>
</dl>

; --quit_acct_mgr: same as "--acct_mgr detach".<dl><dt>

--quit_acct_mgr
</dt>
<dd>
same as "--acct_mgr detach".
</dd>
</dl>


## State queries 
; --get_cc_status:          Show CPU/GPU/network run modes and network connection status (version 6.12+)<dl><dt>

--get_cc_status
</dt>
<dd>
Show CPU/GPU/network run modes and network connection status (version 6.12+)
</dd>
</dl>

; --get_state:              Show complete client state<dl><dt>

--get_state
</dt>
<dd>
Show complete client state
</dd>
</dl>

; --get_tasks:              Show tasks<dl><dt>

--get_tasks
</dt>
<dd>
Show tasks
</dd>
</dl>

; --get_task_summary {pcedsrw}: Show tasks (1 task per line). Options: {{New in|7.24}}<dl><dt>

--get_task_summary {pcedsrw}
</dt>
<dd>
Show tasks (1 task per line). Options: {{New in|7.24}}
</dd>
</dl>

* <tt>p</tt>: project name
* <tt>c</tt>: completion %
* <tt>e</tt>: elapsed time
* <tt>d</tt>: deadline
* <tt>s</tt>: status
* <tt>r</tt>: resource usage
* <tt>w</tt>: WU name
; --get_old_tasks:          Show reported tasks from last 1 hour (not 24 hours as shown in online help)<dl><dt>

--get_old_tasks
</dt>
<dd>
Show reported tasks from last 1 hour (not 24 hours as shown in online help)
</dd>
</dl>

; --get_simple_gui_info:    Show projects and active tasks<dl><dt>

--get_simple_gui_info
</dt>
<dd>
Show projects and active tasks
</dd>
</dl>

; --get_file_transfers:     Show file transfers<dl><dt>

--get_file_transfers
</dt>
<dd>
Show file transfers
</dd>
</dl>

; --get_project_status:     Show status of all projects<dl><dt>

--get_project_status
</dt>
<dd>
Show status of all projects
</dd>
</dl>

; --get_project_urls:       List URLs of attached projects, one per line<dl><dt>

--get_project_urls
</dt>
<dd>
List URLs of attached projects, one per line
</dd>
</dl>

; --get_disk_usage:         Show disk usage by project<dl><dt>

--get_disk_usage
</dt>
<dd>
Show disk usage by project
</dd>
</dl>

; --get_proxy_settings:     Get proxy settings<dl><dt>

--get_proxy_settings
</dt>
<dd>
Get proxy settings
</dd>
</dl>

; --get_messages seqno:     Show messages with sequence numbers beyond the given <tt>seqno</tt><dl><dt>

--get_messages seqno
</dt>
<dd>
Show messages with sequence numbers beyond the given <tt>seqno</tt>
</dd>
</dl>

; --get_host_info:          Show host info<dl><dt>

--get_host_info
</dt>
<dd>
Show host info
</dd>
</dl>

; --version, -V:            Show core client version<dl><dt>

--version, -V
</dt>
<dd>
Show core client version
</dd>
</dl>


## Control operations 
; --task URL task_name operation {--window_station ws} {--desktop dt} {--display dp}: Do operation on a task, identified by the project master URL and the task name.  operations:<dl><dt>

--task URL task_name operation {--window_station ws} {--desktop dt} {--display dp}
</dt>
<dd>
Do operation on a task, identified by the project master URL and the task name.  operations:
</dd>
</dl>

* <tt>suspend</tt>: temporarily stop work on task
* <tt>resume</tt>: allow work on task
* <tt>abort</tt>: permanently stop work on task
* <tt>graphics_window</tt>: open graphics in a window. The optional <tt>desktop</tt>/<tt>window_station</tt> (Windows) or <tt>display</tt> (X11) arguments specify the display.
* <tt>graphics_fullscreen</tt>: open graphics fullscreen

; --project URL operation: Do operation on a project, identified by its master URL.  Operations:<dl><dt>

--project URL operation
</dt>
<dd>
Do operation on a project, identified by its master URL.  Operations:
</dd>
</dl>

* <tt>reset</tt>: delete current work and get more;
* <tt>detach</tt>: delete current work and don't get more;
* <tt>update</tt>: contact scheduling server;
* <tt>suspend</tt>: stop work for project;
* <tt>resume</tt>: resume work for project;
* <tt>nomorework</tt>: finish current work but don't get more;
* <tt>allowmorework</tt>: undo nomorework
* <tt>detach_when_done</tt>: detach project

; --file_transfer URL filename {retry | abort}: Do operation on a file transfer<dl><dt>

--file_transfer URL filename {retry | abort}
</dt>
<dd>
Do operation on a file transfer
</dd>
</dl>


; --set_run_mode {always | auto | never} [duration]():  Set run mode.<dl><dt>

--set_run_mode {always | auto | never} [duration]()
</dt>
<dd>
Set run mode.
</dd>
</dl>

* <tt>always</tt>: do CPU work always
* <tt>auto</tt>: do work only when allowed by preferences
* <tt>never</tt>: don't do work
If duration is zero or absent, this mode is permanent. Otherwise, after 'duration' seconds elapse, revert to last permanent mode.

; --set_gpu_mode {always | auto | never} [duration]():  Set GPU mode.  Like set_run_mode but applies to GPU computation.<dl><dt>

--set_gpu_mode {always | auto | never} [duration]()
</dt>
<dd>
Set GPU mode.  Like set_run_mode but applies to GPU computation.
</dd>
</dl>


; --set_network_mode {always | auto | never} [duration](): Set network mode. Like set_run_mode but applies to network transfers<dl><dt>

--set_network_mode {always | auto | never} [duration]()
</dt>
<dd>
Set network mode. Like set_run_mode but applies to network transfers
</dd>
</dl>


; --set_proxy_settings http_server_name http_server_port http_user_name http_user_passwd socks_server_name socks_server_port socks_version socks5_user_name socks5_user_passwd: Set proxy settings (all fields are mandatory). {{New in|6.6.12}} (exists but doesn't work before 6.6.12).<dl><dt>

--set_proxy_settings http_server_name http_server_port http_user_name http_user_passwd socks_server_name socks_server_port socks_version socks5_user_name socks5_user_passwd
</dt>
<dd>
Set proxy settings (all fields are mandatory). {{New in|6.6.12}} (exists but doesn't work before 6.6.12).
</dd>
</dl>


; --run_benchmarks:  Run CPU benchmarks<dl><dt>

--run_benchmarks
</dt>
<dd>
Run CPU benchmarks
</dd>
</dl>


; --set_screensaver_mode on|off blank_time {--desktop desktop} {--window_station window_station} {--display display}: Tell the core client to start or stop doing fullscreen graphics, and going to black after blank_time seconds. The optional arguments specify which desktop/windows_station (Windows) or display (X11) to use.<dl><dt>

--set_screensaver_mode on|off blank_time {--desktop desktop} {--window_station window_station} {--display display}
</dt>
<dd>
Tell the core client to start or stop doing fullscreen graphics, and going to black after blank_time seconds. The optional arguments specify which desktop/windows_station (Windows) or display (X11) to use.
</dd>
</dl>


; --read_global_prefs_override: Tell the core client to read the [global_prefs_override.xml](PrefsOverride) file, and incorporate any global preferences indicated there.<dl><dt>

--read_global_prefs_override
</dt>
<dd>
Tell the core client to read the [global_prefs_override.xml](PrefsOverride) file, and incorporate any global preferences indicated there.
</dd>
</dl>


; --quit: Tell the core client to quit<dl><dt>

--quit
</dt>
<dd>
Tell the core client to quit
</dd>
</dl>


; --read_cc_config: Reread the configuration files, to include any app_config.xml existing in the project folders. ([cc_config.xml](Client_configuration)).<dl><dt>

--read_cc_config
</dt>
<dd>
Reread the configuration files, to include any app_config.xml existing in the project folders. ([cc_config.xml](Client_configuration)).
</dd>
</dl>


## Miscellaneous 

; --help, -h: Show options and commands<dl><dt>

--help, -h
</dt>
<dd>
Show options and commands
</dd>
</dl>


## Examples 

It's not hard to write useful scripts based on <code>boinccmd</code>, as long as you know your way around Unix tools.
Here's one to run 'update' on all attached projects on your client:

for url in $(boinccmd --get_project_status | sed -n 's/\s*master URL: //p'); do
done

If you have [remote RPCs](Controlling_BOINC_remotely) set up on your clients,
you can attach a project on all 50 machines by looping over a list of IPs:

for num in $(seq 2 50); do
done;

That will connect to the machines 192.168.42.2 - 192.168.42.50 using the [RPC password](Controlling_BOINC_remotely) '1234'
and make them attach to <tt><nowiki>http://project_url/</nowiki></tt>
with the specified account key.

# Command completion for boinccmd 

The BASH shell has a useful facility to complete commands when you press `<Tab>`. There is a [script](https://github.com/BOINC/boinc/blob/master/client/scripts/boinc.bash) which goes a bit further and lets BASH complete boinc and boinccmd commands and options.

For example if you type **`boinccmd --get_<Tab>`** it gives you all commands which begin with `--get_`:
~$ boinccmd --get_
--get_cc_status            --get_project_status
--get_disk_usage           --get_proxy_settings
--get_file_transfers       --get_results
--get_host_info            --get_screensaver_mode
--get_messages             --get_simple_gui_info
--get_project_config       --get_state
--get_project_config_poll
If you now press `p` and then `<Tab>` again the selection is reduced to:
~$ boinccmd --get_pro
--get_project_config       --get_project_status
--get_project_config_poll  --get_proxy_settings
and so on. The script also completes host names after the `--host` option.

To use this command completion, save [this script](https://github.com/BOINC/boinc/blob/master/client/scripts/boinc.bash) on a file (e.g. `boinc.bash`) and source it in bash:
~$ source boinc.bash
