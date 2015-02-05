	
	#!comment XXX  this page is outdated as hell! is it still relevant at all?
	

For some platforms, you can download the BOINC 'core client' by itself. The download files have names like:

	
	boinc_5.2.13_powerpc-apple-darwin.zip
	boinc_4.19_sparc-sun-solaris2.7
	

This type of installation requires that you be familiar with the UNIX command-line interface.

After downloading the file:

    * chmod +x the executable.
    * Put the executable into a separate directory (say, boinc/).
    * Run the executable.
	
	boinc_client --daemon
	
    (substitute the actual name of the core client for *boinc_client* in the above example.) 
    * Get your account key.
      * If you don't have an account on the project yet, you can create it from `boinc_cmd`:
	
	boinc_cmd --create_account http://setiathome.berkeley.edu/ john@example.com password1234 "John Doe"
	
      Alternatively, create the account on the project website.
      * If you already have an account, use your existing email and password:
	
	boinc_cmd --lookup_account http://setiathome.berkeley.edu/ john@example.com password1234
	
    * Use the account key (printed by boinc_cmd in the previous step) to attach:
	
	boinc_cmd --project_attach http://setiathome.berkeley.edu df0d93e384a2700f70e0bc45a1b2c96c
	

For more information about boinc_cmd, see [BOINC command tool](BoincCmd), and `boinc_cmd --help`.

The core client is controlled by a number of other [command-line options, configuration files, and environment variables](UnixClient).

You may want to [automatically start the core client](AutoStart) at boot time.

Several [tools](MacAdminTools) for Macintosh system administrators are available to:

    * automatically start BOINC as a daemon or system service at boot time
    * implement improved security for stand-alone clients
    * prevent BOINC Manager from launching automatically when selected users log in. 

# Special cautions for Mac OS X

Normally, you should not install the separate command client if you are running the BOINC Manager. The BOINCManager.app bundle contains an embedded copy of the core client. The installer adds the BOINC Manager to the installing user's list of *Login Items* so it launches automatically whenever that user logs in. To have BOINC Manager run automatically when other users log in, you can manually add the BOINC Manager to each user's Login Items.

On Mac OS X, the core client executable is named *boinc*.

If you wish to run the embedded core client without launching the Manager, a typical command is:

	
	/Applications/BOINCManager.app/Contents/resources/boinc -redirectio -dir /Library/Application\ Support/BOINC\ Data/
	    

Normally, quitting the BOINC Manager also quits the embedded core client. But if you launch the core client (as in the above example) before launching the BOINC Manager, then it will continue to run even after the user quits the Manager.

On Mac OS X, the BOINC screen saver also will launch the Manager's embedded core client and will kill it when the screen saver is dismissed, but only if the core client was not already running.

If you must mix the stand-alone core client and the BOINC Manager on the same Mac OS X system, be careful of the following:

    * The BOINC Manager installer sets the set_user_id (S_ISUID) and set_group_id (S_ISGID) permission bits for the BOINC Manager and its embedded core client executable files. This causes BOINC to always run with the effective user ID set to the installing user. This may cause permission problems if the stand-alone core client tries to access the same data as a different user. See [The Secure BOINC Client](SandboxUser) for more information.
    * By default, the stand-alone core client expects the data to be in the same directory containing the executable. But the BOINC Manager sets the current directory to "/Library/Application Support/BOINC Data/" before launching the embedded core client. 

If you want BOINC to operate on a separate set of data for each user on a Mac OS X system, then the stand-alone core client may be appropriate. But to avoid permission problems, make sure that users who have their own core client don't run the BOINC Manager, unless you have set permissions up properly with the special [administrator tools](MacAdminTools).