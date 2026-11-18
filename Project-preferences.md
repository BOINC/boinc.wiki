These preferences apply only to a particular project.
You edit them on that project's web site.

''Example: should BOINC use GPUs when computing for this project?'' 

To edit project preferences, log in to the project web site.
Go to your Account page and click on the link next to "Preferences for this project".
(Note: the wording and links may be different on some projects.)

This will show you the Project Preferences page

<img src="https://github.com/BOINC/boinc/wiki/images/Project_prefs.jpg" width="800px" title="Project preferences">

If you want to change anything, click **Edit preferences** at the bottom of the page

&nbsp;&nbsp;&nbsp; When you change your preferences on the web, the changes won't take effect immediately on your computer; they'll take effect the next time your computer connects to the project's server.

&nbsp;&nbsp;&nbsp;: If you want this to happen immediately, bring up the BOINC Manager on your computer, select the project, and click ''Update''.
&nbsp;&nbsp;&nbsp;: If you're running BOINC on several computers, preference changes will eventually propagate to all of them.

## List of project preferences

Project preferences include:

* **Resource share**: The amount of computing resources (CPU time, disk space) allocated to a project is proportional to this number. The default is 100.
**Note**: this is not a percentage. If a computer has 2 projects added, each with resource share 100, each project will get half the resources.  If a project is given a resource share of 0 it will not receive any resources unless other projects are unable to provide tasks. Using the value 0 is known as 'setting a backup project': you are advised always to leave at least one project with a non-zero resource share, otherwise the backup project system cannot function normally.

* **Use CPU**: Run jobs that use only the CPU.
* **Use AMD GPU**: Run jobs that use ATI GPUs.
* **Use NVIDIA GPU**: Run jobs that use NVIDIA GPUs.
* **Use Intel GPU**: Run jobs that use Intel GPUs.
* **Use Apple GPU**: Run jobs that use Apple GPUs.

* **Is it OK for {project name} and your team (if any) to email you?**: Whether the project should send you newsletters, or notifications from the forums by email.
* **Should {project name} show your computers on its web site?**: Whether the project should show information about your computers (their CPU and OS type, benchmark ratings etc.; not their names or IP addresses) on its web site.
* **Default computer location**: The location assigned to computers that attach to this account.
* **Project-specific preferences**: Defined by the project; e.g., to specify color schemes for the graphics.
* **Run only the selected applications**: Choose which applications you want to run.  **Note**: Not all projects give this option.
* **If no work for selected applications is available, accept work from other applications?**: When there is no work for an application as chosen in the previous preference, can the project else send you work for another application that does have work?
