## Client runtime environment

The BOINC client runs apps in a particular way.
Each job runs in its own directory;
its input and output files either reside in that directory,
or are linked to a 'project directory' where jobs can share files.
The app communicates with the BOINC client by
sending messages via shared memory.

The runtime environment is described [here](App-runtime-environment).
You don't need to know the details but you
should understand the basic ideas.

## Tools

* [Adding applications and platforms](xadd)
* [[Adding app versions]]

## Native apps

A **native app** is one that uses the runtime system directly.
You need to make minor modifications to the source code,
compile it with BOINC header files,
and link it with the BOINC runtime library.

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
  * [[Graphics apps]]
  * [[API for graphics apps]]
  * [[Graphics apps using HTML]]

## Specialized application types
* [Non-CPU-intensive applications](NonCpuIntensive)
* [Sporadic applications](Sporadic-Applications)
* [Apps that do network communication](NetworkApps)
* [Intermediate upload](IntermediateUpload)
* [[Trickle messages]]

## Languages other than C/C++
* [FORTRAN](FortranApps)
* [Java](JavaApps)
* [Python](PythonApps)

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
* [[Job level scheduler customization]]
