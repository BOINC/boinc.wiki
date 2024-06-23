*  [The Main View](#main)
*  [Top Bar Menu](#menu)
*  [Tasks Window](#tasks)
*  [Projects Window](#projects)
*  [The Event Log Window](#event)

The **Simple View** window is the default interface of the [BOINC Manager](BOINC_Manager).
It provides a simple set of controls and is designed for non-technical users.
More control is provided by the [Advanced view](Advanced_view). 

The Simple View window can be opened from the [BOINC icon](BOINC_Manager) in the notification area (Windows) or Dock (Mac OS X).

This page describes the current BOINC 7.6 client software.
If you are using an older version, [please upgrade now](http://boinc.berkeley.edu/download.php).

##  <h3 id="main">The Main View</h3> 
The Simple View window looks like this on Windows:



<img src="https://github.com/BOINC/boinc/wiki/images/7.6.simple_view.jpg" width="275px" title="The BOINC Manager Simple View window on Windows, showing the SETI@home project.">
 

and like this on the Mac:


<img src="https://github.com/BOINC/boinc/wiki/images/7.6.sv_mac.jpg" width="275px" title="The BOINC Manager Simple View window on the Macintosh, showing the World Community Grid project.">


The Simple View is compliant with the majority of screen readers for the visual impaired.<br>
The whole of the Simple View can be skinned, including the command buttons.
If you are interested in making skins, please check [Creating a skin for the BOINC Manager](Creating_a_skin_for_the_BOINC_Manager).

##  <h3 id="mneu">Top Bar Menu</h3> 

The Simple View has the following menus:


<img src="https://github.com/BOINC/boinc/wiki/images/7.6.sv_file_menu.jpg" width="200px" title="File menu">

  * **Close Window**:  Minimizes the BOINC Manager to the notification area or Dock. Note that closing the manager using the 'X' button on the title bar will close the window, not exit BOINC. Shortcut key combo: CTRL + W.


<img src="https://github.com/BOINC/boinc/wiki/images/7.6.sv_view_menu.jpg" width="200px" title="View menu">

  * **Skin**:  Allows you to switch between different skins, when you have installed different ones.
  * **Advanced View...**: Will switch BOINC Manager to show the [Advanced view](Advanced_view). Shortcut key combo: SHIFT + CTRL + A.


<img src="https://github.com/BOINC/boinc/wiki/images/7.6.sv_options_menu.jpg" width="200px" title="View menu">

  * **Computing preferences...**: Opens a dialog window allowing you to override your **[preferences](preferences)** locally. 
  * **Other options...**:  Opens a dialog window allowing you to set up BOINC Manager.


<img src="https://github.com/BOINC/boinc/wiki/images/7.6.sv_tools_menu.jpg" width="200px" title="Tools menu">

  * **Add project**: Enroll this computer in a project. You will be asked to enter the project's URL and your account details, which is the email address and password you desire to use for an existing or new project registration. For World Community Grid enter the member name and password previously established when registering there (required!). Also see topic [Choosing and joining projects](Choosing_and_joining_projects) for more registration information.
  * **Event Log**: Shows status and error messages in a separate window. Can be opened by pressing ''SHIFT+CTRL+E'' simultaneously, ''Command+Shift+E'' on a Macintosh


<img src="https://github.com/BOINC/boinc/wiki/images/7.6.sv_help_menu.jpg" width="200px" title="Help menu">

  * **BOINC Help**: Opens the [Wiki page](BOINC_Help) with useful starter links. 
  * **BOINC Manager**: Open this web page with instructions for using the BOINC manager. The F1 function key also does this.
  * **BOINC website**: Open the main BOINC web page.
  * **About BOINC Manager**: Show BOINC manager version number and whether the client is 32bit or 64bit. **Note**: on the Macintosh, this command is under the BOINC menu.  

##  <h3 id="tasks">Tasks Window</h3> 

In the Tasks window, when you click on the Tasks drop-down button, you can see which project's tasks are running.
You can select the individual ones that are showing.
A red sign in front of the task means it's stopped/suspended, a green sign means that it is busy and in progress.
Underneath this is the slide show of images about the selected task and project.
When there is no slide show available, BOINC will show the project description in this place. 


<img src="https://github.com/BOINC/boinc/wiki/images/7.6.sv_slide1.jpg" width="250px" title="Slide show with images">

<img src="https://github.com/BOINC/boinc/wiki/images/7.6.sv_slide2.jpg" width="250px" title="Slide show with text">

<img src="https://github.com/BOINC/boinc/wiki/images/7.6.sv_slide3.jpg" width="250px" title="Slide show with text">
</center>

The Elapsed time shows how long the active task has been worked on,
the Remaining (estimated) value shows how long BOINC estimates that it's going to take to finish this task.
Underneath that is a progress bar, which shows the progress of the task in percentages. 

This is followed by a **Task commands** button, through which you can command what BOINC should do with the task: 
  * **Graphics**: If the science application supports graphics, this option will be enabled. Graphics will open in a separate window. Not all projects have graphics. 
  * **Suspend**: Suspends the selected task. 
  * **Abort**: Aborts the selected task. Aborting will delete the file from the computer, you will not be able to get it back. 
  * **Properties**: Shows the properties of the selected task. 

##  <h3 id="projects">Projects Window</h3> 

In the Projects window, when you click on the Add Project button,
the Add project or Account Manager wizard pops up, allowing you to add a new project or attach BOINC to an account manager.
When you click on the Tasks drop-down button, you can select whichever project you like,
and then use the **Project Web Pages** button to navigate to the project,
while the **Project Commands** button allows you to give specific commands to BOINC. 

The "Work done for this project" line shows the total credit you have received for this project. 

* **Project Web Pages** 
  * These buttons are generated by the project and will change from project to project. In general though, there will be a direct link to the project web pages, the forums, and to your account on that project.

* **Project Commands**   
  * **Update**: Connect to the project; report all completed results, get more work if necessary, and get your latest preferences. 
  * **Suspend/Resume**: Suspends or resumes any further processing of this project. 
  * **No new tasks**: Do not download any additional work for this project. 
  * **Allow new tasks**: Allow the project to download additional work. Only when status is No new tasks. 
  * **Reset project**: Stop the project's current work, if any, and start from scratch. Use this if BOINC has become stuck for some reason. Any unreported results and tasks in progress will be discarded. 
  * **Remove**: Your computer will stop working for the project. Any tasks still in progress, uploading or to be reported will be discarded! 
  * **Properties**: Shows the properties of the selected project.  


##  <h3 id="event">The Event Log window</h3> 

The event log shows detailed messages about what BOINC is doing.
Press **CTRL+SHIFT+E** to open the Event Log window.
In Simple View it can only be reached by the keyboard combination. 

**Advanced level**: you can [control what messages are shown](Client_configuration).
Messages are written to the file 'stdoutdae.txt'.


<img src="https://github.com/BOINC/boinc/wiki/images/7.6.sv_event_log.jpg" title="The BOINC Manager Event Log window.">


Click on one or more messages to enable the following additional buttons:

* **Show only this project**: When selected, shows only the messages from the project selected. Can only show one project at a time. Will continue showing this project until deselected.
* **Copy All**: Copies all the messages to the clipboard.
* **Copy Selected**: Copies the highlighted messages to the clipboard. To highlight multiple messages, hold down the CTRL key (Windows) or Command key (Mac) and then click on the messages you want to store in the clipboard. You can then click on the 'Copy selected messages' button to copy them to the clipboard.
* **Close**: Closes the Event Log window. Else it'll stay open indefinitely, or until BOINC Manager is closed.
