[[PageOutline]]

# Overview documents (read these first)
* [Volunteer computing](VolunteerComputing) and [grid computing](DesktopGrid)
* [BOINC in a nutshell](BoincIntro)
* [Why use BOINC? ](WhyUseBoinc)
* [Tutorial #1: Quick start](QuickStart)
* [Basic concepts](BasicConcepts)
* [Adapting applications](AppIntro)
* [Jobs and data](DataFlow)
* [Validation](ValidationSummary)
* [Security issues](SecurityIssues)
* [Tutorial #2: Project creation cookbook](CreateProjectCookbook)

# Distributed computation with BOINC
* Computing model
  * [Platforms](BoincPlatforms)
  * [Applications and versions](AppVersion)
  * [Jobs](JobIn)
  * [Redundancy and errors](JobReplication)
  * [Work distribution](WorkDistribution)
  * [Locality scheduling](LocalityScheduling)
  * [Trickle messages](TrickleMessages)
* Data management
  * [Files and file references](BoincFiles)
  * [File compression](FileCompression)
  * [Explicit client file management](PhysicalFileManagement)

# Developing BOINC applications

* [Overview](AppIntro)
  * [The BOINC wrapper](WrapperApp)
  * [Example applications](ExampleApps)
* Basic APIs
  * [API for native apps](BasicApi)
  * [Cross-platform utility functions](AppDev)
* Special types of applications
  * [Multicore applications](AppMultiThread)
   * [OpenCL CPU applications](OpenclCpu)
  * [Applications that use GPUs](AppCoprocessor)
   * [CUDA applications](CudaApps)
   * [OpenCL applications](OpenclApps)
  * [Non-CPU-intensive applications](NonCpuIntensive)
  * [Apps that run in VirtualBox virtual machines](VboxApps)
  * [MPI applications](MpiApps)
* Specialized APIs
  * [Startup and status data](StatusApi)
  * [Diagnostics](DiagnosticsApi)
  * [Trickle messages](TrickleApi)
  * [Intermediate upload](IntermediateUpload)
  * [Apps that do network communication](NetworkApps)
  * [API for wrappers](OptionsApi)
* Adding graphics
  * [Graphics apps](GraphicsApps)
  * [Using OpenGL](GraphicsApi)
  * [Using HTML](GraphicsHtml)
* Customized scheduling
  * [Plan classes](AppPlan)
   * [Specifying plan classes in XML](AppPlanSpec)
   * [Specifying plan classes in C++](PlanClassFunc)
  * [Job-level scheduler customization](JobSched)
* Languages other than C/C++
  * [FORTRAN](FortranApps)
  * [Java](JavaApps)
  * [Python](PythonApps)
  * [PyMW: Python master/worker system](PyMw)
* [Dynamic library naming issues](AppLibraries)
* [Building applications](CompileApp)
  * [Windows](CompileAppWin)
  * [Mac OS X](BuildMacApp)
  * [Linux](CompileAppLinux)
  * [Android](AndroidBuildApp)
  * [CUDA and OpenCL](wiki:GPUApp)
* [Debugging applications](AppDebug)
  * [Windows](AppDebugWin)
  * [Android](AppDebugAndroid)
* [Testing applications](BetaTest)

# Creating a BOINC project

* [What is a project?](ServerComponents)
  * [The project URL](MasterUrl)
  * [Directory structure](ServerDirs)
* [Setting up a BOINC server](ServerIntro)
  * [The make_project script](MakeProject)
* [The project configuration file](ProjectConfigFile)
  * [Project options](ProjectOptions)
  * [Daemons](ProjectDaemons)
  * [Periodic tasks](ProjectTasks)
* [Adding applications/platforms](XaddTool)
* [Adding application versions](AppVersionNew)
* [Administrative web interface](HtmlOps)
* [Project control](StartTool)
* [Project security](ProjectSecurity)
  * [Encryption utility program](KeySetup)
  * [Code signing](CodeSigning)
* [Launching your project](ProjectLaunch)
* [Using Secure Socket Layer (SSL)](SecureHttp)
* Internals
  * [The BOINC database](DataBase)
  * [Other job-processing daemons](BackendPrograms)
  * [Server-side file deletion](FileDeleter)
  * [Database purging utility](DbPurge)

# Submitting and handling jobs

* [Introduction](JobIntro)
* [Input and output templates](JobTemplates)
* Local job submission
  * [Staging input files](JobStage)
  * [Submitting jobs locally](JobSubmission)
  * [Work generators](WorkGeneration)
* [Web-based job submission](WebSubmit)
  * [Per-user file sandbox](FileSandbox)
  * [Example: LAMMPS](LammpsRemote)
* [Remote job submission](RemoteOverview)
  * [Remote management of input files](RemoteInputFiles)
  * [Remote access to output files](RemoteOutputFiles)
  * [Job submission](RemoteJobs)
  * [Example: treeThreader](TreeThreader)
* Managing multiple job submitters
  * [Access control and quotas](MultiUser)
  * [Prioritizing jobs](MultiUserPriority)
* [Validating results](ValidationIntro)
   * [Custom validators](ValidationSimple)
   * [Homogeneous redundancy](HomogeneousRedundancy)
   * [Homogeneous App Version](HomogeneousAppVersion)
   * [Adaptive replication ](AdaptiveReplication)
* [Handling completed jobs](AssimilateIntro)
* [Canceling jobs](CancelJobs)
* [APIs for job-processing programs](BackendUtilities)
* [Broadcast and targeted jobs](AssignedWork)
* [The status of completed jobs](JobStatus)
* [Single job submission](SingleJob)
* [Multi-size applications](MultiSize)

# Maintaining a BOINC project

* [Trouble-shooting server components](ServerDebug)
* [Upgrading a project's server software](ToolUpgrade)
  * [Server software change log](ServerUpdates)
* [Increasing server capacity](MultiHost)
* [Log rotation](LogRotate)
* [Watchdogs](WatchDog)
* [Stripcharts](StripChart)

# Project web site

* [Customize web site content](WebConfig)
* [Customize web site appearance with CSS](StyleSheets)
* [Protection from spam](ProtectionFromSpam)
* [Creating and managing message boards](WebForum)
* [Project news](ProjectNews)
* [Web site translation](TranslateProject)
* [Badges](BadgeDoc)
* [Server status page](ServerStatus)
* [Profile screening](ProfileScreen)
* [Caching](WebCache)
* [Adding a wiki](MediaWiki)
* [Integration with WordPress](WordPressInt)
* [Integration with Drupal](DrupalIntegration)

# Communicating with volunteers

* [Recruiting and retaining volunteers](VolunteerRecruit)
* [GUI URLs](GuiUrls)
* [Notices](ProjectNotices)
* [Requiring that volunteers accept Terms of Use](TermsOfUse)
* [Adding project graphics to the manager's simple view](ProjectSkin)

# Miscellaneous

* [Accepting donations through PayPal](PayPalDonations)
* [Alternative ways to grant credit](CreditAlt)
* [Blacklisting hosts](BlackList)
* [Campus-level BOINC projects](VirtualCampusSupercomputerCenter)
* [Code signing using X509 certificates](CertSig)
* [Combining BOINC with Grids and clusters](GridIntegration)
* [Configuring MySQL for BOINC](MysqlConfig)
* [Controlling account creation](AccountControl)
* [Export credit data as XML](DbDump)
* [Importing BOINC-wide teams](TeamImport)
* [Including opaque data in scheduler request messages](ClientOpaque)
* [LDAP authentication](LdapSupport)
* [Per-app credit](PerAppCredit)
* [Project-specific preferences](ProjectSpecificPrefs)
* [User app selection](AppFiltering)
* [Volunteer storage](VolunteerStorage)
* [What to do when you run out of database IDs](DbIds)

# Unsupported software
* [Boinc remote job submission](RemoteJob)
* [Leiden remote job submission](UserJobs)

