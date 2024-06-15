
To edit computing preferences in the BOINC Manager, select ''Computing preferences...'' from the Options menu. 

The dialog shows at the top whether preferences you are using prefs from a project, and if so, which one.


<img src="https://github.com/BOINC/boinc/wiki/images/Using_local_prefs.jpg" width="400px" title="Using local preferences.">


<img src="https://github.com/BOINC/boinc/wiki/images/Using_web_prefs.jpg" width="400px" title="Using local preferences.">


Clicking on **Use web prefs**: restores web-based preferences and closes the dialog. 

#  Simple view 

The simple view dialog lets you control only a subset of preferences:


<img src="https://github.com/BOINC/boinc/wiki/images/7.6.new_simple_preferences.jpg" width="300px" title="Simple View local preferences.">

  * **Suspend when computer is on battery**: Check this to suspend computing on portables when running on battery power.
  * **Suspend when computer is in use**: Check this to suspend computing and file transfers when you're using the computer.
  * **'In use' means mouse/keyboard input in last N minutes**: This determines when the computer is considered 'in use'.
  * **Compute only between X and Y**: Compute only during a particular period each day. 
  * **Use at most N % of CPU time**: Suspend/resume computing every few seconds to reduce CPU temperature and energy usage. Example: 75% means compute for 3 seconds, wait for 1 second, and repeat. 
  * **Transfer files only between X and Y**: Transfer files only during a particular period each day.
  * **Use no more than N GB of disk space**: Limit the totals amount of disk space used by BOINC.

#  Advanced view 

The Advanced view dialog lets you control all the computing prefs.
It has 4 tabs:

* Control [computing preferences](Preferences#Computing).


<img src="https://github.com/BOINC/boinc/wiki/images/7.6.Computing_tab.jpg" width="300px" title="Advanced View local preferences, processor usage tab.">


* Control [network preferences](Preferences#Network).


<img src="https://github.com/BOINC/boinc/wiki/images/7.6.Network_tab.jpg" width="300px" title="Advanced View local preferences, network usage tab.">


* Control [disk and memory preferences](Preferences#Memory).


<img src="https://github.com/BOINC/boinc/wiki/images/7.6.Disk_and_Memory_tab.jpg" width="300px" title="Advanced View local preferences, Disk and memory usage tab.">


* Control scheduling of computing and communication.


<img src="https://github.com/BOINC/boinc/wiki/images/7.6.Daily_schedules_tab.jpg" width="300px" title="Advanced View local preferences, Daily schedules tab.">


This lets you specify time ranges during which BOINC can compute and communicate,
and lets you override this on specific days of the week.
Use 24-hour time notation (00:00 to 23:59).
