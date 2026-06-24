Though at present ATI Radeon cards do not support as many projects as Nvidia cards, ATI's have a very high performance in those projects that they do. Therefore, when you are active in one of those projects, you might want to consider upgrading to a recent Radeon card.

## Projects with **ATI/AMD** applications:
* [Collatz Conjecture](http://boinc.thesonntags.com/collatz/) has [various applications](http://boinc.thesonntags.com/collatz/apps.php) for Ati/AMD cards, ranging from CAL/Brook applications for Windows and Windows 64bit to OpenCL applications for Intel 64-bit Mac OS 10.5 and later.
* [DistrRTgen](http://boinc.freerainbowtables.com/distrrtgen/) has an [application](http://boinc.freerainbowtables.com/distrrtgen/apps.php) for Ati/AMD OpenCL capable cards (Windows only).
* [DNETC@Home](http://dnetc.net/) (Windows and Linux 32bit) **This is by now a Retired project** Succeeded by the Moo! Wrapper.
* [Einstein@Home](http://einstein.phys.uwm.edu/) has a [Binary Radio Pulsar Search (Arecibo) application](http://einstein.phys.uwm.edu/apps.php) for Ati/AMD OpenCL capable cards (Windows and Linux). 
* [Milkyway@home](http://milkyway.cs.rpi.edu/milkyway/) (OpenCL support and Double precision GPU required, so a Radeon 47xx, 48xx, 58xx, 59xx, 69xx, 77xx, 78xx, 79xx; FirePro V87xx, V78xx, V88xx, V98xx; FireStream 92xx, 93xx) (Windows only)
* [Moo!](http://moowrap.net/) (Driver v10.4 or later, Ati Runtime (not older AMD), [Minimum device memory 250MB](http://moowrap.net/forum_thread.php?id=16).
* [POEM@Home](http://boinc.fzk.de/poem/) has a [POEM++ OpenCL application](http://boinc.fzk.de/poem/apps.php) for Ati/AMD OpenCL capable cards (Windows and Linux). 
* [PrimeGrid (Proth Prime Search (Sieve)](http://www.primegrid.com/) (Windows, Linux and Mac OS X; OpenCL support required, so a Radeon HD4xxx -or equivalent FirePro/FireStream- or higher)
* [Seti@Home](http://setiathome.berkeley.edu/) can be run on Ati/AMD cards using an application from [Lunatics](http://lunatics.kwsn.net/index.php?module=Downloads;catd=9). Be careful, not for the faint of heart. Read the instructions and try to understand them before you proceed!
* [SETI@home Beta](http://setiweb.ssl.berkeley.edu/beta/) (Windows only)
* [World Community Grid](https://secure.worldcommunitygrid.org/index.jsp) is on the verge of launching a Windows GPU client. An OpenCL 1.1 capable card is needed, so HD 5xxx and higher. The test ran on a Llano APU as well.

You will -at this moment- generally get the most performance out of the latest and highest models Radeon cards, the 58xx, 59xx, 69xx, 77xx, 78xx and 79xx families. Mind you: not all Radeon 5xxx cards have the same features, e.g. a feature like double precision -needed for Milkyway@home- is *NOT* to be found in a HD 57xx or lower, nor in the HD 68xx series. Radeon cards are not the only cards manufactured by Ati/AMD that support double precision either.

## Get the latest BOINC software
* [Download and install](http://boinc.berkeley.edu/download.php) the latest version of the BOINC software. 

## Get the latest Ati driver
Run BOINC, and look at the Messages.
If BOINC reports a GPU, your current driver is OK. Otherwise
* [Get latest ATI driver](http://support.amd.com/us/gpudownload/Pages/index.aspx). 

It never hurts to check whether there is a more recent driver though.

### Things to be aware of
* By default, your GPU will be used only when you are not using the computer; otherwise graphical updates become jerky. If you want to use the GPU all the time, you must change your [preferences](preferences).
* You can [configure BOINC](Client-configuration#Options) to not use GPUs when particular applications are running.
* You can [configure BOINC](Client-configuration#Options) to not use specific GPUs on a multi-GPU system.
* If you have questions or problems related to GPUs, check the [BOINCFAQ](http://boincfaq.mundayweb.com/index.php?language=1&view=471).
