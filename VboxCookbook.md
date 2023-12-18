# Deploying a VM app: cookbook

This document shows how to run an existing
Linux/Intel application on BOINC.
We'll use BOINC's
[Virtualbox wrapper](VboxApps) to allow
the application to run on Windows and Mac hosts
as well as Linux.

## The example app

We'll use an app called 'worker' that is included with BOINC.
This takes a text file, converts it to uppercase,
and writes it to an output file.
The names of the input and output files
are passed as command-line arguments.

We'll assume you're on a Linux/Intel computer
with the BOINC server software installed.
You can run 'worker' manually:

```
cd ~/boinc/samples/worker

cat > infile
Some Mixed-case Text
^D

worker_2_x86_64-pc-linux-gnu infile outfile

cat outfile
SOME MIXED-CASE TEXT
```
Note that the name of the executable
includes '2' (a version number)
and 'x86_64_linux_gnu' (a platform name).
This is because files are immutable in BOINC.

## Download the VM image

BOINC supplies a VM image designed for
use with VM apps.
It's a stripped-down Linux image, with
no development tools (gcc etc.) or GUI software (X11 etc.).
It has the Virtualbox guest extensions installed
so that it can access 'shared directories'
passed in from the host system.

## Create the app

Go to your project's admin web interface
and create an application named ```worker_vm```.

## Create in/out templates

## Set up app version directory and files

We'll create an app version for Windows/x64.
Create the directory structure:

```
cd ~/projects/test
mkdir -p apps/worker_vm/1.0/windows_x86_64__vbox_64
cd apps/worker_vm/1.0/windows_x86_64__vbox_64
```

Create the following files in that directory:

* ```boinc_resolve_1```: copy this from ```~/boinc/samples/vboxwrapper/boinc_resolve_1```.
* ```run_worker_1.sh```: this contains:
```
#! /bin/sh

mkdir /root/project
mount -t vboxsf project /root/project
inpath=`./boinc_resolve in`
outpath=`./boinc_resolve out`

./worker $inpath $outpath
```
* vbox_job_worker_1.xml: contains
```xml
<vbox_job>
    <memory_size_mb>4096</memory_size_mb>
    <os_name>Linux26_64</os_name>
    <share_slot_dir/>
    <share_project_dir/>
    <multiattach_vdi_file>vm_image_x64_1.vdi</multiattach_vdi_file>
</vbox_job>
```
* ```vboxwrapper_26207_windows_x86_64.exe```:
copy this from ```~/boinc/samples/vboxwrapper/vboxwrapper_26207_windows_x86_64.exe```.
* version.xml: contains
```xml
<version>
    <file>
        <physical_name>vboxwrapper_26207_windows_x86_64.exe</physical_name>
        <main_program/>
    </file>
    <file>
        <physical_name>worker_2_x86_64-pc-linux-gnu</physical_name>
        <logical_name>worker</logical_name>
        <copy_file/>
    </file>
    <file>
        <physical_name>run_worker_test4_4.sh</physical_name>
        <logical_name>boinc_app</logical_name>
        <copy_file/>
    </file>
    <file>
        <physical_name>boinc_resolve_2</physical_name>
        <logical_name>boinc_resolve</logical_name>
        <copy_file/>
    </file>
    <file>
        <physical_name>vbox_job_test4_3.xml</physical_name>
        <logical_name>vbox_job.xml</logical_name>
    </file>
    <file>
        <physical_name>vm_image_x64_1.vdi</physical_name>
        <logical_name>vm_image.vdi</logical_name>
        <copy_file/>
    </file>
    <dont_throttle/>
    <is_wrapper/>
</version>
```
* vm_image_x64_1.vdi
* worker_2_x86_64-pc-linux-gnu

## What's going on under the hood

* Mount the 'shared' directory at ```/root/shared```.
* Run ```/root/shared/boinc_app```.
* Shut down

