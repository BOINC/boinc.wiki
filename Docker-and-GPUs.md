This is a planning document for supporting GPU computing
in Docker/Podman with BOINC.
The eventual goal is to support

* multiple GPU types (discrete: NVIDIA, AMD;
integrated: Intel, Apple Silicon, ARM Mali, Qualcomm Adreno);
* multiple API/toolkits: CUDA, OpenCL, Metal;
* multiple OSs: Windows (with WSL), Linux, MacOS.

A BOINC project scientist wanting to do Docker/GPU
computing would need to supply (for Intel and/or ARM):

1. A Dockerfile specifying a base image and possibly some libraries.
1. An executable that runs in the container.
They'd build this on Linux, possibly in a container;
we call this the 'build environment'.

The scientist would then create BUDA variants
for each processor/GPU combination,
with plan classes like `docker_nvidia_opencl`.

If the scientist uses OpenCL, they could create a 'generic app' that
can use any GPU that supports OpenCL, and maybe multicore CPU as well.
(They'd use multiple BUDA variants, with the same executable).
However, to maximize performance they might want to
create versions for each GPU type.

We need to

1. Create cookbooks showing projects how to do the above.
1. Figure out what's needed in the client, BOINC WSL distro, and docker_wrapper.
1. for Linux/MacOS, what libraries (if any)
does the volunteer need to install?

# Building Linux GPU apps

Instructions for building Linux GPU apps.
You can do this on a Linux system, a container, or a WSL distro.

On Windows, for testing purposes, you might want to build the apps
in the target WSL distro (boinc-buda-runner).
That lets you test them without involving BOINC or moving files around.

## NVIDIA/CUDA

Install the NVIDIA and GNU compilers:

https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64&Distribution=Debian&target_version=13

```
wget https://developer.download.nvidia.com/compute/cuda/repos/debian13/x86_64/cuda-keyring_1.1-1_all.deb
sudo dpkg -i cuda-keyring_1.1-1_all.deb
sudo apt-get update
sudo apt-get -y install cuda-toolkit-13-3
export PATH=$PATH:/usr/local/cuda-13.3/bin
```
Build CUDA Samples:
https://github.com/NVIDIA/cuda-samples/blob/master/README.md

```
sudo apt install -y git cmake
git clone https://github.com/NVIDIA/cuda-samples.git
cd cuda-samples
cmake -B build
cd build
make -j$(nproc)
```

If all builds well you can also "make install"
to put the binaries in a central location.
You can then use "podman cp" to copy execs to a running podman container
to see how they run NVIDIA apps.
After "make install" they will be in cuda-samples/release
(../release in relation to your build directory):

```
cd ../release

# start an interactive podman container shell in one wsl window:

podman run -it --rm --device nvidia.com/gpu=all --security-opt=label=disable --name boinc_cuda docker.io/library/debian:stable-slim /bin/bash

# copy to podman container

podman cp vectorAdd boinc_cuda:/
podman cp transpose boinc_cuda:/
etc

# go to the WSL window running the podman bash shell and try to run ie:

./vectorAdd
./transpose
etc
```

Note of course that once you close this container you lose all these programs,
so you may want to save this running container
as a new image to reuse later,  via the "podman commit" command.

## Python CUDA apps & containers

TODO

# Executing GPU apps: Windows

The following are steps to be done
in the BOINC WSL distro (boinc-buda-runner)
to enable it to run GPU apps in Podman.

## CUDA

Download the Debian 13 Slim tarball, e.g. debian13_slim.tar.gz
OR build it yourself from docker, e.g.:

https://hub.docker.com/layers/library/debian/13-slim/images/sha256-16299d0907c6383b73d648a0eb69a1c76b753b859e4998a490f8fe3cd909bebf

```
# get the Debian 13 slim image
docker pull debian:13-slim

# save to local file
docker save -o debian13_slim.tar debian:13-slim
gzip debian13_slim.tar
```
Now in Windows you can create a WSL Linux using this small Debian13 distro;
in an administrator Windows PowerShell run:

```
# to remove old wsl install:
wsl --unregister debian_slim

# NB: replace [username] with your Users\* directory
wsl --import debian_slim C:\Users\[username]\AppData\Local\wsl\debian_slim ./debian13_slim.tar.gz

# to launch this distro
wsl -d debian_slim

# we'll at least need sudo right away
apt update ; apt install -y sudo vim wget

# probably sensible to add a boinc user once in the WSL shell, e.g.:
useradd boinc --shell /bin/bash

# probably add the boinc account to the /etc/sudoers file,
# i.e. add a line after %sudo, i.e. vi /etc/sudoers
useradd boinc --shell /bin/bash

# you probably have to make a boinc home dir:
mkdir /home/boinc
chown boinc:boinc /home/boinc

# add this line after root entry in /etc/sudoers
boinc   ALL=(ALL:ALL) ALL

# set password for boinc account
passwd boinc

# do the rest from this new boinc account
su - boinc

```

Windows needs its native drivers for NVIDIA of course,
but containers launched from WSL
also need the NVIDIA Container Toolkit to pass through CUDA instructions
to the underlying operating system (so no NVIDIA drivers needed in WSL)

In the running WSL, e.g. wsl -d debian_slim, install NVIDIA Container Toolkit and podman  https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html

```
sudo apt-get update && sudo apt-get install -y --no-install-recommends \
   ca-certificates \
   curl \
   gnupg2

curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg \
  && curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
    sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
    sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list

sudo apt-get update

export NVIDIA_CONTAINER_TOOLKIT_VERSION=1.19.0-1
  sudo apt-get install -y \
      nvidia-container-toolkit=${NVIDIA_CONTAINER_TOOLKIT_VERSION} \
      nvidia-container-toolkit-base=${NVIDIA_CONTAINER_TOOLKIT_VERSION} \
      libnvidia-container-tools=${NVIDIA_CONTAINER_TOOLKIT_VERSION} \
      libnvidia-container1=${NVIDIA_CONTAINER_TOOLKIT_VERSION}

# important step is configuring WSL for the NVIDIA containers:
sudo nvidia-ctk cdi generate --output=/etc/cdi/nvidia.yaml

# now install podman and run containers with CUDA GPU apps
sudo apt install -y podman

# install nvidia container toolkit for this WSL installation
# per https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html:
sudo apt-get install -y nvidia-container-toolkit
```

podman example run command:

```
podman run --rm --device nvidia.com/gpu=all --security-opt=label=disable ubuntu nvidia-smi -L
```

This will pull a small NVIDIA ready container,
output should be a line listing your GPU information e.g.:
```
_GPU 0: NVIDIA GeForce RTX 5060 Ti (UUID: GPU-0c5b2b4f-7b5e-0e50-b7b6-934235d41d3e)_
```
You can specify a GPU to use in an environment variable CUDA_VISIBLE_DEVICES.  
```
export CUDA_VISIBLE_DEVICES=0
```
(where 0 is the GPU # to run on)

This can also be set on the podman (or docker) command line:

```
podman run --rm -e CUDA_VISIBLE_DEVICES=0 --device nvidia.com/gpu=all --security-opt=label=disable ubuntu nvidia-smi -L
```

### Example Commands with Podman

* pull a slim debian container to run in podman
```
podman pull docker.io/library/debian:stable-slim
```

* list podman images - you can see it's a small container image, ~80MB

```
podman images
```

* run nvidia command in the container (returns a line of GPUs installed, if any)

```
podman run --rm --device nvidia.com/gpu=all --name boinc_cuda docker.io/library/debian:stable-slim nvidia-smi -L
```

* run this container as a shell

```
podman run -it --rm --device nvidia.com/gpu=all --security-opt=label=disable --name boinc_cuda docker.io/library/debian:stable-slim /bin/bash
```

## Win/OpenCL/NVIDIA

See
https://www.google.com/search?q=accessing+an+NVIDIA+GPU+using+opencl+from+a+podman+container+in+WSL

Host: needs to have standard NVIDIA drivers.

In the WSL distro:
```
curl -fsSL https://github.io | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-ctk.gpg
curl -s -L https://github.io | \
    sed 's@deb https://@deb [signed-by=/usr/share/keyrings/nvidia-ctk.gpg] https://@g' | \
    sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
sudo apt-get update
sudo apt-get install -y nvidia-container-toolkit-base
```
Install Container Device Interface (CDI):
```
sudo nvidia-ctk cdi generate --output=/etc/cdi/nvidia.yaml
```
Check:
```
nvidia-ctk cdi list
```

To run the container (docker_wrapper):
```
podman run -it --rm \
  --device nvidia.com/gpu=all \
  --security-opt label=disable \
  ubuntu:24.04 \
  bash
```

To test (in container):
```
apt-get update && apt-get install -y clinfo
clinfo
```

## Win/OpenCL/ATI

See https://www.google.com/search?q=accessing+an+ATI+GPU+using+opencl+from+a+podman+container+in+WSL

Install AMD software for WSL on the Win host (not the WSL distro):
https://www.amd.com/en/resources/support-articles/release-notes/RN-RAD-WIN-24-10-21-01-WSL-2.html

Shut down WSL
```
wsl --shutdown
```
In the WSL distro:
```
sudo usermod -aG video $USER
sudo usermod -aG render $USER
```
Restart WSL distro.

To run container:
```
podman run --rm -it \
  --device /dev/kfd \
  --device /dev/dri \
  --group-add keep-groups \
  rocm/dev-ubuntu-22.04:latest clinfo
```
To verify: run `clinfo` in container.

Video on using PyTorch in docker:
https://www.youtube.com/watch?v=RVT1iLShkJs


## When to configure the WSL distro?

When should GPU libraries be installed in boinc-buda-runner?
Possibilities:

1. Pre-install everything, for all GPU types.
    * con: it would contain stuff for GPUs the host doesn't have

1. As WSL commands from the BOINC client
(based on GPUs present on host).
    * con: versioning issues
    * con: need to do asynch; complexity
    * pro: works if user adds GPU

1. As a script included in boinc-buda-runner.
E.g. the client would run config_cuda in the distro
if an NVIDIA GPU is present.
    * pros, cons: similar to above

1. In the boinc-buda-runner installer.
This would detect the GPUs (how?)
and install the appropriate support.
    * pro: delays are during installation

Our current plan is to use 4.

## Conveying GPU info from WSL to the client

The client needs to know which GPU/toolkit combinations
are usable in the WSL distro.
This may differ from the GPU usability in the host Win system
(e.g. because library installation in the WSL distro
failed for some reason).

For this purpose, the WSL distro contains a file `gpus.json`
with the following format:
```json
[
{
        "name": "nvidia",
        "has_cuda": true
},
{
        "name": "intel_gpu",
        "has_opencl": true
}
]
```
`name` is `NVIDIA`, `AMD`, `intel_gpu`, or `apple_gpu`.
For other OpenCL GPUs, it's the vendor and model name,
e.g. `Qualcomm Adreno`.
It can also be `CPU`, indicating that the CPU
can be accessed via OpenCL.

# Linux

## CUDA
## OpenCL

# MacOS

## OpenCL

## Metal
