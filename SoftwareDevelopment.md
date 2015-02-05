[[PageOutline]]
BOINC is free software, distributed under the [General Public License](Lesser)(http://www.gnu.org/copyleft/lesser.html)
(LGPL), version 3 or later.
The University of California holds the copyright on all BOINC source code.
By submitting contributions to the BOINC code,
you irrevocably assign all right, title, and interest, including copyright and all copyright rights,
in such contributions to The Regents of the University of California,
who may then use the code for any purpose that it desires.

* [The BOINC development process](DevProcess)
* [Help wanted - programming](DevProjects)
* [Quality Assurance Workflow](DevQualityAssurance) (under discussion)
* [Help wanted - translation](TranslateIntro)
* [boinc_dev](//email_lists.php), an email list for BOINC developers
* [Coding style](CodingStyle)
* [Debugging the client on Windows](DebugClientWin)

# Get and build BOINC software
* [Get source code](SourceCodeGit)
* [Software prerequisites](SoftwarePrereqsUnix)
* [Building on Unix](BuildSystem)
   * [Installing python-mysqldb](PythonMysql)
* [Building applications](CompileApp)
* [Building the client](CompileClient)
  * [Building the client on Android](AndroidBuildClient)
  * [Linux VM for building 'compatible' client](VmCompatibility)

# Design docs for current development

* [Simplified attach process](SimpleAttach)
* BOINC on Android
  * [GUI discussion](AndroidGuiDiscuss)
  * [GUI development items](AndroidBoincTodo)
  * [Current implementation](AndroidBoincImpl)
  * [Building apps](AndroidBuildApp)
  * [Original planning document](AndroidBoinc)
* [Unifying Web and GUI Prefs](PrefsUnification)

# Design docs for proposed development

* [Generalized credit](CreditGeneralized)
* [Scheduling for multi-user projects](PortalFeatures)
* [Job prioritization](JobPrioritization)
* [Maintaining upload statistics](UploadStatistics)
* [Locality scheduling redesign](LocalityNew)
* [Support for OpenID](OpenId)
* [Remodel of computing prefs ](PrefsRemodel)
* [support for synchronous GPU apps](GpuSync)
* [rewrite of HTML code using a Web Template Engine](WebTemplateProposal)
* [Windows Issues](WindowsIssues)

# Implementation notes

## Client: general

* [Client data model](ClientDataModel)
* [File structure](ClientFiles)
* [FSM structure](ClientFsm)
* [Main loop logic](ClientLogic)
* [Host measurements](HostMeasurement)
* [Host identification](HostId)
* [Memory management](MemoryManagement)
* [GUI notices](wiki:Notifications)
* [Client app configuration](ClientAppConfig)

## Client: scheduling
* [Client scheduling policies](ClientSched)

## Client: packaging

* [Sandbox implementation](//sandbox.php)
* [Windows installer (V5) ](ClientSetupLogicWin)
* [Client package layout for Unix](UnixClientPackage)
* [Version 6 Windows installer, design](ClientSetupWinSix)
* [Version 6 Windows installer, implementation](ClientSetupLogicWinSix)
* [Unix client packaging](UnixClientPackage)
* [Spec info for RPMs](RpmSpec)

## Client: screensaver
* [Screensaver enhancements](ScreensaverEnhancements)

## Client: Manager
* [BOINC Manager](ManagerImpl)
* [Redesign of Choose Project page](ProjectSelect)

## Server: general

* [Job size matching](JobSizeMatching)
* [Multi-user project features](MultiUser)
* [APIs for remote job submission](RemoteJobs)
* [Homogeneous app version](HomogeneousAppVersion)
* [job runtime estimation](RuntimeEstimation)
* [Credit system as of 5/2010 ](CreditNew)
* [The BOINC database](DataBase)
* [Backend state transitions](BackendState)
* [The logic of backend programs](BackendLogic)
* [Debugging server components](ServerDebug)
* [Notes on BOINC server security](ServerSecurity)
* [Export statistics for 3rd-party sites](DbDump)
* [Single-job submission](SingleJobImpl)
* [Adaptive replication](AdaptiveReplication)
* [Low-level validator framework](ValidationLowLevel)


## Server: scheduler
* [Scheduler job matchmaking](SchedMatch)

## Server: Packaging

* [Unix project packaging](UnixProjectPackage)

## PHP code (web pages and RPCs)
* [PHP database abstraction layer](PhpDb)
* [Style Sheets](StyleSheets)

## Protocols

* [Protocol overview](CommIntro)
* [The scheduling server protocol](RpcProtocol)
* [Scheduling server timing and retry policies](RpcPolicy)
* [Data server protocol](FileUpload)
* [Persistent file transfers ](PersFileXfer)
* [XML notes](XmlNotes)

## Simulation
* [BOINC Client Emulator](The)(http://boinc.berkeley.edu/dev/sim_web.php)
* [BOINC server emulator](EmBoinc)(http://gcl.cis.udel.edu/projects/emboinc/index.php)

## Source code documentation (in progress)
* [API](//doxygen/api/html/index.html)
* [Client](//doxygen/client/html/index.html)
* [Manager](//doxygen/manager/html/index.html)
* [Server components](//doxygen/server/html/index.html)
* [PHP code](//doxygen/web/html/index.html)

## Miscellaneous

* [Volunteer data archival](VolunteerDataArchival)
* [BOINC/Condor integration](CondorBoinc)
* [Low latency computing](LowLatency)
* [Credit system proposal](CreditProposal)
* [Organizational Grid Management](OrgGrid)
* [Python-based simplified app development](PythonAppDev)
* [Python master/worker system](PythonMw)
* [Cross-project user identification](CrossProjectUserId)
* [Simulator of a project using locality scheduling](//loc_sim/)
* [Preferences](PrefsImpl)
* [Trickle messages](TrickleImpl)
* [How to see what has changed between two versions of an executable](VersionDiff)
* [XML formats](XmlFormat)
* [Diagnostics API](DiagnosticsApi)
* [Simple Account Creation](Proposal/ProjectSimpleAccountCreation)
* [BOINC on Phones](wiki:BOINConPhones)

# Historical
Design docs for old versions, or for ideas that never happened.

* [Virtual machine apps (deprecated)](VmApps)
* [Old client scheduling policies](ClientSchedOld)
* [Client scheduling changes](ClientSchedOctTen)
* [Client CPU/GPU scheduling](GpuSched)
* [Work fetch and GPUs](GpuWorkFetch)
* [Automatic update](AutoUpdate)
* [Automated estimation of job characteristics](AutoFlops)
* [Python testing framework](PythonFramework)
* [Version 4 runtime system](//api_v4.php)
* [Mac/Intel plan](//mac_intel.php)
* [Old Mac project plan](//mac_devgroup.php)
* [Design of version 5 setup](//new_setup.php)
* [Mac Menubar](//menubar.php)
* [Usability discussion](//suggestions.php)
* [Screensaver logic](ScreensaverLogic)


