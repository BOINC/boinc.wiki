You can specify plan classes using an XML file with the format
```xml
<plan_classes>
   <plan_class>
      ... specification of a plan class
   </plan_class>
   ... more plan class specifications
</plan_classes>
```

Name this file ```plan_class_spec.xml``` and put it in your project directory.
This will replace the built-in plan classes.

An example configuration file is [here](https://github.com/BOINC/boinc/blob/master/sched/plan_class_spec.xml.sample).
This file specifies the [predefined plan classes](Plan-classes#predefinedplanclasses).

The specification of a plan class has the following format.
All elements except ```<name>``` are optional.
In version numbers, MM is major, mm is minor, RR is release.

## General

```xml
<name>X</name>
```
the name of the plan class; must obey the [rules for names](Plan-classes#Planclassnames).
```xml
<disabled/>
```
this plan class is disabled
```xml
<max_core_client_version>MMmmRR</max_core_client_version>
```
send only to BOINC clients of less than or equal version number.
```xml
<min_core_client_version>MMmmRR</min_core_client_version>
```
send only to BOINC clients of greater than or equal version number.
```xml
<user_id>N</user_id>
```
send only to hosts belonging to given user (e.g. cluster nodes).
```xml
<projected_flops_scale>x</projected_flops_scale>
```
multiply projected FLOPS by this factor.
   Use this to favor one class over another.
   For example, if you have both SSE and non-SSE versions, use 1.1 and 1.0 respectively.
```xml
<os_regex>regex</os_regex>
```
send only to hosts whose operating system version matches the given regular expression.
  If the regular expression starts with '!', negate its sense (this is not standard regex notation).
```xml
<min_os_version>x</min_os_version>
```
send only to hosts with at least this OS version, represented as an integer as follows:
   
* Mac OS: the version is represented as MMmmRR,
where MM is the Darwin major version, mm is the Darwin minor version, and RR is the Darwin release.
The correspondence between Mac OS versions and Darwin versions
is given [here](https://en.wikipedia.org/wiki/Darwin_(operating_system)) (click on Show).
For example, Mac OS version 13.5 is Darwin version 22.6.3,  which is represented as 220603

* Windows: Windows 7 SP1 is reported as "(Microsoft Windows 7 ..., Service Pack 1, (06.01.7601.00))";
    the numerical version is 601760100.
    More information is [here](http://en.wikipedia.org/wiki/Comparison_of_Microsoft_Windows_versions).
* Linux and Android: the kernel version is reported as "2.6.3"; the numerical version is 20603.
```xml
<max_os_version>x</max_os_version>
```
max numerical OS version (see above)

```xml
<min_libc_version>227</min_libc_version>
```
(Linux) Minimum libc version (e.g. 2.27).
An executable built on recent Linux may not run on older systems.
You may want to build your app on the [Compatibility VM](CompileAppLinux).
```xml
<cpu_feature>x</cpu_feature>
```
a required CPU feature (such as sse3). You can include more than one.
```xml
<cpu_vendor_regex>regex</cpu_vendor_regex>
```
send only to hosts whose CPU vendor matches the regular expression.
  If the regular expression starts with '!', negate its sense.
  Example CPU vendors are "GenuineIntel" and "AuthenticAMD",
  so to match Intel CPUs you could use
```xml
<cpu_vendor_regex>.*Intel</cpu_vendor_regex>
```
```xml
<cpu_model_regex>regex</cpu_model_regex>
```
the host's CPU model must match the regular expression.
  If the regular expression starts with '!', negate its sense.
```xml
<infeasible_random>X</infeasible_random>
```
the app version won't be used with probability X.

The following elements let you use a project preference to decide whether to use the app version:
```xml
<project_prefs_tag>x</project_prefs_tag>
```
the name of the tag
```xml
<project_prefs_regex>x</project_prefs_regex>
```
the contents must match this regular expression.
  If the regular expression starts with '!', negate its sense.
```xml
<project_prefs_default_true/>
```
treat the absence of the project_prefs_tag (i.e. the user didn't set it yet) as if the project_prefs_regex matched.

The following elements restrict the use of a particular app version to a certain range of workunits or batches:
```xml
<min_wu_id>x</min_wu_id>
```
minimum required workunit ID
```xml
<max_wu_id>x</max_wu_id>
```
maximum allowed workunit ID
```xml
<min_batch>x</min_batch>
```
minimum required batch #
```xml
<max_batch>x</max_batch>
```
maximum allowed batch #

## Hyperthreading

We distinguish between "logical" and "physical" CPUs.
Processors with hyperthreading have two logical CPUs per physical CPUs.
The numbers of usable logical and physical CPUs on a host are denoted NLC and NPC.
"Usable" refers to computing preferences,
which allow volunteers to limit the % of CPUs (logical and physical) that can be used.

Pre-7.14 versions of the BOINC client measure and report only NLC.
For these clients, we conservatively assume that NPC is max(1, N/2).

```xml
<physical_cpus>[0|1]</physical_cpus>
```
If set, each application thread uses a physical CPU;
   the default is logical CPU.

Floating-point intensive apps should use this,
since pairs of logical CPUs generally share an FPU.
Multi-thread VM-based apps should do so as well, since VirtualBox may refuse to create a VM with more threads than NPC.

Note: the number of CPUs sent to the client,
and visible to the user, is in terms of logical CPUs.
If ```<physical_cpus>``` is set, and the host is hyperthreaded,
this will be twice the number of threads;
i.e. for a sequential app it will be 2.

## Multithread apps

By default, apps are assumed to use 1 thread.
Plan classes for apps that use multiple threads
(possibly a variable number, depending on the host)
use the following elements.

If ```<physical_cpus>``` is set, NCPUS refers to NPC, otherwise to NLC.

```xml
<min_ncpus>N</min_ncpus>
```
run only on hosts with NCPUS >= N.
```xml
<max_threads>N</max_threads>
```
Use max(N, NCPUS) threads.

```xml
<nthreads_cmdline>0|1</nthreads_cmdline>
```
if set, pass command-line args ```--nthreads N```
  to the app, where N is the number of threads to use.
```xml
<mem_usage_base_mb>X</mem_usage_base_mb>
```
```xml
<mem_usage_per_cpu_mb>Y</mem_usage_per_cpu_mb>
```
if specified, estimated memory usage (in Megabytes) is X + NY,
where N is the number of CPUs used.
Pass this to the app with a ```--memory_size_mb X``` command-line arg.

## GPU apps

Each GPU has a 'type' string.
For the original GPU vendors this is
`nvidia`, `amd`, `intel`, or `apple`.
For other GPUs it's the model name,
e.g. `QUALCOMM Adreno (TM)`.

A GPU plan class must specify a type.
There are two ways of doing this:
```xml
<gpu_type>X</gpu_type>
```
specifies a particular type.

```
<gpu_type_regex>...</gpu_type_regex>
```
Accept GPUs show type matches the regular expression,
e.g. `Ardeno.*`.

Optional elements:
```xml
<cpu_frac>x</cpu_frac>
```
the fraction of total FLOPs that are done by the CPU.
This is used to calculate CPU usage and estimated FLOPS.
Default 0.1.
```xml
<min_gpu_ram_mb>x</min_gpu_ram_mb>
```
The minimum amount of GPU RAM.
This is needed because older clients report total RAM
but not available RAM.
```xml
<gpu_ram_used_mb>x</gpu_ram_used_mb>
```
require this much available GPU RAM
```xml
<gpu_peak_flops_scale>x</gpu_peak_flops_scale>
```
scale GPU peak speed by this in calculating projected FLOPS (default 1).
```xml
<ngpus>x</ngpus>
```
how many GPUs will be used (possibly fractional); default 1.
If negative, calculate the number as the the RAM usage (gpu_ram_used_mb) divided by the GPU RAM size.
```xml
<min_driver_version>x</min_driver_version>
```
minimum display driver version.
AMD driver versions are represented as MMmmRRRR.
NVIDIA driver versions are represented as MMMmm.
```xml
<max_driver_version>x</max_driver_version>
```
maximum display driver version
```xml
<gpu_utilization_tag>x</gpu_utilization_tag>
```
you can use a project-specific preferences to let users specify GPU usage.
This is the tag name.
```xml
<without_opencl>0|1</without_opencl>
```
send this version only to hosts without OpenCL capability
```xml
<min_gpu_peak_speed>X</min_gpu_peak_speed>
```
use only GPUs with peak speed >= X
```xml
<max_gpu_peak_speed>X</max_gpu_peak_speed>
```
use only GPUs with peak speed <= X

## AMD/ATI GPU apps

```xml
<cal/>
```
Requires CAL libraries
```xml
<need_ati_libs/>
```
Require libraries named "ati", not "amd".
```xml
<need_amd_libs/>
```
Require libraries named "amd".
You can verify which DLLs your application is linked against using
[Dependency Walker](http://www.dependencywalker.com/) against your application.
If your executable contains DLL names prefixed with 'amd', use this option.
These flags are usually not needed for OpenCL apps.

```
<min_amd_simd_width>
```
Min SIMD width.
Old cards (GCN) have 16, new cards (RDNA) have 32.

```xml
<min_cal_target>N</min_cal_target>
```
```xml
<max_cal_target>N</max_cal_target>
```
Min and max CAL targets:
```c
typedef enum CALtargetEnum {
    CAL_TARGET_600,                /**< R600 GPU ISA */
    CAL_TARGET_610,                /**< RV610 GPU ISA */
    CAL_TARGET_630,                /**< RV630 GPU ISA */
    CAL_TARGET_670,                /**< RV670 GPU ISA */
    CAL_TARGET_7XX,                /**< R700 class GPU ISA */
    CAL_TARGET_770,                /**< RV770 GPU ISA */
    CAL_TARGET_710,                /**< RV710 GPU ISA */
    CAL_TARGET_730,                /**< RV730 GPU ISA */
    CAL_TARGET_CYPRESS,            /**< CYPRESS GPU ISA */
    CAL_TARGET_JUNIPER,            /**< JUNIPER GPU ISA */
    CAL_TARGET_REDWOOD,            /**< REDWOOD GPU ISA */
    CAL_TARGET_CEDAR,               /**< CEDAR GPU ISA */
    CAL_TARGET_RESERVED0,
    CAL_TARGET_RESERVED1,
    CAL_TARGET_WRESTLER,            /**< WRESTLER GPU ISA */
    CAL_TARGET_CAYMAN,              /**< CAYMAN GPU ISA */
    CAL_TARGET_KAUAI,           /** added by me **/
    CAL_TARGET_BARTS,               /**< BARTS GPU ISA */
    CAL_TARGET_TURKS,          /** added by me **/
    CAL_TARGET_CAICOS   /** added by me **/
} CALtarget;
```

## NVIDIA GPU apps

```xml
<min_nvidia_compcap>MMmm</min_nvidia_compcap>
```
minimum compute capability
```xml
<max_nvidia_compcap>MMmm</max_nvidia_compcap>
```
maximum compute capability

## CUDA apps

```xml
<cuda/>
```
Requires CUDA libraries
```xml
<min_cuda_version>MMmmm</min_cuda_version>
```
minimum CUDA version
```xml
<max_cuda_version>MMmmm</max_cuda_version>
```
maximum CUDA version

## OpenCL apps (CPU or GPU)

```xml
<opencl/>
```
include this for OpenCL applications
```xml
<min_opencl_version>MMmm</min_opencl_version>
```
minimum OpenCL version
```xml
<max_opencl_version>MMmm</max_opencl_version>
```
maximum OpenCL version
```xml
<double_precision_fp/>
```
reject plan class if the device doesn't support double precision floating point math

## OpenCL apps for AMD
```xml
<min_opencl_driver_revision>MMmmrr</min_opencl_driver_revision>
```
minimum OpenCL driver revision
```xml
<max_opencl_driver_revision>MMmmrr</max_opencl_driver_revision>
```
maximum OpenCL driver revision

## Apple Silicon GPUs with Metal ##
```xml
<min_metal_support>n</min_metal_support>
```
Minimum Metal version, specified as int (major version only)

## OpenCL GPUs ##
```
<double_precision_fp/>
```
Require double-precision floating-point support.

## VirtualBox apps

```xml
<virtualbox/>
```
[VirtualBox](VirtualBox) application; send only to hosts with [VirtualBox](VirtualBox) installed
```xml
<min_vbox_version>MMmmrr</min_vbox_version>
```
minimum [VirtualBox](VirtualBox) version
```xml
<max_vbox_version>MMmmrr</max_vbox_version>
```
maximum [VirtualBox](VirtualBox) version
```xml
<exclude_vbox_version>MMmmrr</exclude_vbox_version>
```
exclude a particular [VirtualBox](VirtualBox) version (can have > 1 of these)
```xml
<is64bit/>
```
64-bit application.
```xml
<vm_accel_required/>
```
send only to hosts with enabled VM hardware acceleration.

Note: [VirtualBox](VirtualBox) apps can be multicore
(set ```<min_ncpus>``` and ```<max_threads>```).
However, when sent to hosts without enabled VM hardware acceleration,
they'll be run single-core.

## WSL apps

App versions (for Windows) that use Windows Subsystem for Linux (WSL),
typically using the [[WSL wrapper]].
```xml
<wsl/>
<wsl_os_name>regexp</wsl_os_name>
<wsl_os_version>regexp</wsl_os_version>
```

```<wsl/>``` means that the app version requires WSL.
The other optional elements are regular expressions
that give requirements for the OS and version
of the WSL distro in which jobs will run.

## Docker apps

App versions that run in Docker containers,
typically using the [[Docker Wrapper]].
```xml
<docker/>
```

## Android apps
```xml
<min_android_version>MMmmrr>
```
minimum Android version (e.g. 4.1.2 = 40102)
```xml
<max_android_version>MMmmrr>
```
maximum Android version

## Non-compute-intensive apps
```xml
<avg_ncpus>x</avg_ncpus>
```
average # CPUs used.
Use for [non-compute-intensive](NonCpuIntensive) apps;
for others it's calculated for you.

