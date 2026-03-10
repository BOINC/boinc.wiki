## Client runtime environment

The BOINC client runs apps in a particular way.
Each job runs in its own directory;
its input and output files either reside in that directory,
or are linked to a 'project directory' where jobs can share files.
The app communicates with the BOINC client by
sending messages via shared memory.

* This is described [here](App-runtime-environment).
You don't need to know the details but you
should understand the basic ideas.

## Plan classes

App versions are associated with a 'platform' (CPU type and OS type);
BOINC will only run them on that kind of computer.
By default they're assumed to use 1 CPU.
But some app versions have additional properties and requirements:
they may use multiple CPUs, or they may require a particular GPU.
These needs are described by 'plan classes'.

* [[Plan classes]]
* [[Specifying plan classes in XML]]

## Tools

* [Adding applications and platforms](xadd)
* [[Adding app versions]]

## Native apps

A `native app` is linked with the BOINC runtime library.

* [[API for native apps]]
* [Cross-platform utility functions](AppDev)
* [Example applications](ExampleApps)

## Wrappers

'Wrappers' let you run existing executables under BOINC.

* [The BOINC wrapper](WrapperApp)
* [Apps that run in Docker containers](BoincDocker)
* [Apps that run in VirtualBox virtual machines](VboxApps)

## Multicore applications

* [Multicore applications](AppMultiThread)
* [OpenCL CPU applications](OpenCL-cpu-applications)
* [MPI applications](MpiApps)

## GPU applications
* [Applications that use GPUs](AppCoprocessor)
* [CUDA applications](CudaApps)
* [OpenCL applications](OpenCL-Applications)

## Adding graphics
  * [Graphics apps](GraphicsApps)
  * [Using OpenGL](GraphicsApi)
  * [Using HTML](GraphicsHtml)

## Nonstandard application types
* [Non-CPU-intensive applications](NonCpuIntensive)
* [Sporadic applications](Sporadic-Applications)
* [Apps that do network communication](NetworkApps)
* [Intermediate upload](IntermediateUpload)
* [[Trickle messages]]

## Languages other than C/C++
* [FORTRAN](FortranApps)
* [Java](JavaApps)
* [Python](PythonApps)
* [PyMW: Python master/worker system](PyMw)

## Low-level APIs
* [Startup and status data](StatusApi)
* [Diagnostics](DiagnosticsApi)
* [Trickle messages API](TrickleApi)
* [API for wrappers](OptionsApi)

## Building applications
* [Intro](CompileApp)
* [Windows](CompileAppWin)
* [Mac OS X](BuildMacApp)
* [Linux](CompileAppLinux)
* [Android](AndroidBuildApp)
* [CUDA and OpenCL](GPUApp)
* [Dynamic library naming issues](AppLibraries)

## Debugging applications
* [Debugging applications](AppDebug)
* [Windows](AppDebugWin)
* [Android](AppDebugAndroid)

## Beta-testing applications
* [Beta-testing applications](BetaTest)

## Customizing the scheduler
* [Job-level scheduler customization](JobSched)
