To build BOINC from source on FreeBSD:

1.  go to /usr/ports/net/boinc-client/, open the Makefile in a text editor
1.  change the <code>CONFIGURE_ARGS=--disable-server</code> as follows: 
    1. #### on 32 bit FreeBSD change it to<br><h3>CONFIGURE_ARGS=--disable-server --with-boinc-platform=i686-pc-freebsd --with-boinc-alt-platform=i686-pc-linux-gnu</h3>
    1. #### on 64 bit FreeBSD change it to<br><h3>CONFIGURE_ARGS=--disable-server --with-boinc-platform=x86_64-pc-freebsd --with-boinc-alt-platform=i686-pc-linux-gnu</h3>
1.  do make install clean
1.  if you receive an error like "ELF 0 ....", make sure you have installed
    1. # <h3>/usr/ports/emulators/linux_base-fc4 or higher</h3>
    1. # <h3>sysctl kern.elf32.fallback_brand=3</h3>

There is [additional information](http://people.freebsd.org/~pav/boinc.html) on installing, configuring and running BOINC on FreeBSD.
