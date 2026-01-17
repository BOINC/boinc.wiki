[Docker](https://docker.com) is a system that makes
it easy for BOINC projects to run applications
on Windows, Mac and Linux computers.
It's like VirtualBox but more efficient and easier to use.

Docker itself is a commercial product.
[Podman](https://podman.io) is an open-source
replacement for Docker.
We use Podman because it's free and easier to install.
But if you have Docker installed, BOINC will detect and use it.

Some BOINC projects will use Docker to package their apps.
To run these apps, you need to have Podman or Docker installed on computers
running BOINC.

Eventually we hope to include Podman in the BOINC installer.
For now, you need to install it yourself.
It's easy, and we strongly encourage you to do it.

Instructions for installing Podman:

* [On Windows](Installing-Podman-on-Windows)
* [On Mac](Installing-Podman-on-Mac)
* [On Linux](Installing-Podman-on-Linux)
