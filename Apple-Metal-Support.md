# Introduction
## Hardware

Apple computers can have several types of GPUs: 

* Integrated GPUs: built into the CPU.
For example, Apple Silicon chips (M1 and M2) have built-in GPUs.
This architecture has the advantage that CPU and GPU can share memory efficiently.
* Discrete GPUs connected by Thunderbolt.
These are called 'external GPUs' (eGPUs).
They are typically NVIDIA or AMD.
According to [Apple](https://support.apple.com/en-us/102363),
only Intel Macs support eGPUs.
* Discrete GPUs connected by PCI.
There are signs that
[Apple is phasing this out as well](https://www.techradar.com/news/Heres-why-the-2023-Mac-Pro-doesnt-have-a-discrete-GPU).

## Software

Mac OS lets applications access GPUs via two APIs:

* [OpenCL](https://www.khronos.org/opencl/).
As of now, this is included with Mac OS.
Apple announced that they have stopped supporting it
and at some point will no longer include it.
It's possible that it will be available from elsewhere.

* [Metal](https://developer.apple.com/metal/) is Apple's replacement for
OpenCL and OpenGL.

# BOINC: current

The BOINC client enumerates GPUs using three APIs:

* CAL (AMD)
* CUDA (NVIDIA)
* OpenCL

When the client runs a GPU app,
it tells it which GPU instance to use

# BOINC: proposal

Call Metal to enumerate GPUs

# Questions

If there are multiple Apple Silicon chips,
what does Metal return?
How would we distinguish between them?
How could the client tell an app to use a particular chip?