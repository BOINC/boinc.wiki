*  [Starting the BOINC Manager](#Starting)
*  [The BOINC Manager icon and menu](#icon)
   *  [Windows](#Windows)
   *  [Mac OS X](#Mac)
*  [Visually handicapped](#Visually)

The **BOINC Manager** is a 'control panel' for BOINC.  It provides a graphical interface for monitoring and controlling the [BOINC Client](BOINC_Client) (which is sometimes also called the "core client").
The ''Manager'' is a separate program and does not have to run all the time.   The BOINC Manager can also be used for remote control of a BOINC Client running on another computer (if the client on that computer allows that).

Newer installations of BOINC start the BOINC Manager in the [Simple view](Simple_view). Advanced users can switch to the [Advanced view](Advanced_view) to access additional functionality by using the "View" pull-down menu, as shown here:

<img src="https://github.com/BOINC/boinc/wiki/images/FromSimpletoAdvanced2.png" width="750px" title="Showing how to go from Simple View to Advanced View.">


##  <h2 id="Starting">Starting the BOINC Manager</h2> 
The BOINC Manager can be launched like any other program, from the Start menu in Windows. If you chose the installation option to start BOINC automatically, then the Manager will already be running. You can access it through the icon in the notification area or Dock.

##  <h2 id="icon">The BOINC Manager icon and menu</h2>
The icon menu choices are:

* **Open BOINC Manager**: opens the current BOINC Manager.
* **Snooze**: stop work (computation and file transfer) for one hour or until you cancel it. See also [Activity menu](Advanced_view).
* **About BOINC Manager**: displays useful information about the BOINC Manager.
* **Exit**: exit the BOINC manager and all running BOINC applications. No further work will take place until you run the BOINC Manager again. (On Mac OS X, this menu item is called **Quit**.) 

###  <h3 id="Windows">Windows</h3> 
On Windows, the Manager is represented by an icon in the notification area.
* Double-click on the icon to open the BOINC Manager window.
* Right-click on the icon to access its menu (as shown here). 

<img src="https://github.com/BOINC/boinc/wiki/images/Icon_menu_on_Win7.png" width="200px" title="Right-click on the icon to access its menu.">

Hovering over the BOINC icon will display a status balloon which tells if CPU computing, GPU computing and the network activity are enabled (Windows only).

<img src="https://github.com/BOINC/boinc/wiki/images/Boinc_icon_balloon_win7.png" width="200px" title="Hover mouse over the icon to see the BOINC status.">


###  <h3 id="Mac">Mac OS X</h3>
On Mac OS X, the Manager is represented by icons in both the menubar and the Dock.

* Click on the icon in the menubar or control-click on the icon in the Dock and hold the button down until the menu appears. 

<img src="https://github.com/BOINC/boinc/wiki/images/Mac-menu-dock.png" title="BOINC icon in the Dock.">


##  <h2 id="Visually">Visually</h2> 
Since BOINC 7.4.15 BOINC Manager supports the ability to increase the text size through the Operating System's DPI settings. Just set the DPI to what you want and BOINC Manager, both Simple View and Advanced View, will increase in size. All menus in BOINC will also increase in size. 

Note: the Simple View window may not fit if the text size is made too large; if that happens, Windows 7 attempts to compress it to fit the height of the screen but this creates problems with the Simple View window.
