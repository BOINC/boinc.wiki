# BOINC Design Documents
## Design docs for current development

## Design docs for proposed development
* [VirtualBox shared directories](Virtualbox-Shared-Directories)
    * [VboxApps](VboxApps)
    * [Tutorial](Tutorial_DeployingVMApplications)
    * [VmApps](VmApps.md)
* [Apple Metal Support](Apple-Metal-Support)
* [Scientist interface](Scientist-interface).  This is based on and replaces:
    * [The BOINC out of box experience](The-BOINC-out-of-box-experience)
    * [The BOINC test drive](The-BOINC-test-drive)
* [Command-line job submission](https://github.com/BOINC/boinc/wiki/BOINC-CLI:-command-line-job-submission)
* [Supporting Windows hosts with > 64 cores](WinMulticore)
* [Maintaining upload statistics](UploadStatistics)
* [Locality scheduling redesign](LocalityNew)
* [Support for OpenID](OpenId)
* [Computing preferences version 2](Prefs2)
* [support for synchronous GPU apps](GpuSync)
* [Windows Issues](WindowsIssues)
* [Project config defaults](ProjectDefaults)
* [Reduce use of authenticator](Reduce_usage_of_authenticator)

## Design docs for completed development
* [Work fetch with max concurrent constraints](WorkFetchMaxConcurrent)
* [Keywords](DesignKeywords)
* [Simplified attach process](SimpleAttach)
* [Email Change Notification](EmailChangeNotification)
* [Delete Account](RightToErasure)
* [User Opt-in Consent](UserOptInConsent)
* [Update Password Hashing](PasswordHash)
* [Unifying Web and GUI Prefs](PrefsUnification)
* [Manager menu reorganization](ManagerMenus)
* [Scheduling for multi-user projects](PortalFeatures)
* [Job prioritization](JobPrioritization)
* BOINC on Android
  * [GUI discussion](AndroidGuiDiscuss)
  * [GUI development items](AndroidBoincTodo)
  * [Current implementation](AndroidBoincImpl)
  * [Building apps](AndroidBuildApp)
  * [Original planning document](AndroidBoinc)

## Implementation notes
### Client: general
* [Client data model](ClientDataModel)
* [File structure](ClientFiles)
* [FSM structure](ClientFsm)
* [Main loop logic](ClientLogic)
* [Host measurements](HostMeasurement)
* [Host identification](HostId)
* [Memory management](MemoryManagement)
* [GUI notices](Notifications)
* [Client app configuration](ClientAppConfig)

### Client: scheduling
* [Client scheduling policies](ClientSched)

### Client: packaging
* Security sandbox
    * [Design](https://boinc.berkeley.edu/sandbox_design.php)
    * [Implementation](SandboxUser)
* Linux
    * [Unix client packaging](UnixClientPackage)
    * [Spec info for RPMs](RpmSpec)
    * [Client package layout for Unix](UnixClientPackage)
* Windows
    * [Version 6 Windows installer, design](ClientSetupWinSix)
    * [Version 6 Windows installer, implementation](ClientSetupLogicWinSix)
    * [File layout](ClientSetupLogicWinFileLayout)
    * [Cleanup](ClientSetupLogicWinSixCleanup)
    * [Windows installer (V5)](ClientSetupLogicWin)

### Client: screensaver
* [Screensaver enhancements](ScreensaverEnhancements)

### Client: Manager
* [BOINC Manager](ManagerImpl)
* [Redesign of Choose Project page](ProjectSelect)

### App runtime library
 * [API Implementation](API-Implementation)

### Server: general
* [Job size matching](JobSizeMatching)
* [Multi-user project features](MultiUser)
* [APIs for remote job submission](RemoteJobs)
* [Homogeneous app version](Homogeneous-App-Version)
* [job runtime estimation](RuntimeEstimation)
* [The BOINC database](DataBase)
* [Backend state transitions](BackendState)
* [The logic of backend programs](BackendLogic)
* [Debugging server components](ServerDebug)
* [Notes on BOINC server security](ServerSecurity)
* [Export statistics for 3rd-party sites](DbDump)
* [Single-job submission](SingleJobImpl)
* [Adaptive replication](Adaptive-Replication)
* [Low-level validator framework](ValidationLowLevel)

### Server: scheduler
* [Scheduler job matchmaking](SchedMatch)

### Server: Packaging
* [Unix project packaging](UnixProjectPackage)

### PHP code (web pages and RPCs)
* [PHP database abstraction layer](PhpDb)
* [Style Sheets](StyleSheets)

### Protocols
* [Protocol overview](CommIntro)
* [The scheduling server protocol](RpcProtocol)
* [Scheduling server timing and retry policies](RpcPolicy)
* [Data server protocol](FileUpload)
* [Persistent file transfers](PersFileXfer)
* [XML notes](XmlNotes)

### Simulation
* [The BOINC Client Emulator](https://boinc.berkeley.edu/dev/sim_web.php)
* [EmBoinc BOINC server emulator](http://gcl.cis.udel.edu/projects/emboinc/index.php)

### Credit
* [Notes](CreditNotes)
* [Credit system as of 5/2010](CreditNew)
* [Credit system proposal](CreditProposal)
* [Generalized credit](CreditGeneralized)

### Source code documentation (in progress)
* [API](https://boinc.berkeley.edu/doxygen/api/html/index.html)
* [Client](https://boinc.berkeley.edu/doxygen/client/html/index.html)
* [Manager](https://boinc.berkeley.edu/doxygen/manager/html/index.html)
* [Server components](https://boinc.berkeley.edu/doxygen/server/html/index.html)
* [PHP code](https://boinc.berkeley.edu/doxygen/web/html/index.html)

### Miscellaneous
* [Volunteer data archival](VolunteerDataArchival)
* [BOINC/Condor integration](CondorBoinc)
* [Low latency computing](LowLatency)
* [Organizational Grid Management](OrgGrid)
* [Python-based simplified app development](PythonAppDev)
* [Python master/worker system](PythonMw)
* [Cross-project user identification](CrossProjectUserId)
* [Simulator of a project using locality scheduling](https://boinc.berkeley.edu/loc_sim/)
* [Preferences](PrefsImpl)
* [Trickle messages](TrickleImpl)
* [How to see what has changed between two versions of an executable](VersionDiff)
* [XML formats](XmlFormat)
* [Diagnostics API](DiagnosticsApi)
* [Simple Account Creation](Proposal_ProjectSimpleAccountCreation)
* [BOINC on Phones](BOINConPhones)
* [Extended logging](LogExtension)
* [Power management](PowerManagement)
* [Prefs presers](PrefsPresets)

## Historical
Design docs for old versions, or for ideas that never happened.

* [rewrite of HTML code using a Web Template Engine](WebTemplateProposal)
* [Remodel of computing prefs](PrefsRemodel)
* [Virtual machine apps (deprecated)](VmApps)
* [Old client scheduling policies](ClientSchedOld)
* [Client scheduling changes](ClientSchedOctTen)
* [Client CPU/GPU scheduling](GpuSched)
* [Work fetch and GPUs](GpuWorkFetch)
* [Automatic update](AutoUpdate)
* [Automated estimation of job characteristics](AutoFlops)
* [Python testing framework](PythonFramework)
* [Version 4 runtime system](https://boinc.berkeley.edu/api_v4.php)
* [Mac/Intel plan](https://boinc.berkeley.edu/mac_intel.php)
* [Old Mac project plan](https://boinc.berkeley.edu/mac_devgroup.php)
* [Design of version 5 setup](https://boinc.berkeley.edu/new_setup.php)
* [Mac Menubar](https://boinc.berkeley.edu/menubar.php)
* [Usability discussion](https://boinc.berkeley.edu/suggestions.php)
* [Screensaver logic](ScreensaverLogic)
* [Reduce use of auth impl](Reduce_usage_of_authenticator_implementation)
* [Super host](SuperHost)
* [Team discussion](TeamDiscussion)
