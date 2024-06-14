The advantage of installing BOINC as a daemon on Linux is that it automatically starts when Linux boots and it runs even when no users are logged on.  You may, however, want to stop the daemon for some reason, restart the daemon after you stop it or prevent the daemon from autostarting at boot time.  You will find the following commands helpful.

##Linux (in general)
The "init" script which starts or stops the daemon is the same on any Linux distribution (including Ubuntu or Debian, or Fedora or Red Hat, or SUSE).   It is used by the system at boot time or shutdown time to start or stop the daemon.  You can use it directly from the command line to start or stop the daemon, or check the  status.   You must be root to run this script, so you must either login as root, use the 'sudo' command, or 'su' to root.

<dl><dt>

<code>/etc/init.d/boinc-client start</code
</dt>
<dd>
<code>/etc/init.d/boinc-client start</code>
</dd>
</dl>
&nbsp;&nbsp;&nbsp;- start BOINC client, running as a system daemon
<dl><dt>

<code>/etc/init.d/boinc-client stop</code
</dt>
<dd>
<code>/etc/init.d/boinc-client stop</code>
</dd>
</dl>
&nbsp;&nbsp;&nbsp;- stop the BOINC daemon
<dl><dt>

<code>/etc/init.d/boinc-client restart</code
</dt>
<dd>
<code>/etc/init.d/boinc-client restart</code>
</dd>
</dl>
&nbsp;&nbsp;&nbsp;- stop and start the BOINC daemon
<dl><dt>

<code>/etc/init.d/boinc-client status</code
</dt>
<dd>
<code>/etc/init.d/boinc-client status</code>
</dd>
</dl>
&nbsp;&nbsp;&nbsp;- report on status of the daemon (is it running or not?)

##Fedora/Red Hat
###Using the command line
In Fedora and Red Hat distributions and those based on Red Hat (like CentOS or Mandrake) you use the <code>chkconfig</code> command to turn a service (daemon) on or off at boot time.   In addition to running the "init" script directly, as shown above, you can also use the <code>service</code> command to start or stop a daemon.   Remember that you must be root to run these commands. 

<dl><dt>

<code>chkconfig boinc-client off</code
</dt>
<dd>
<code>chkconfig boinc-client off</code>
</dd>
</dl>
&nbsp;&nbsp;&nbsp;-tells Fedora to not start the daemon at boot time (but does not stop a running daemon)
<dl><dt>

<code>chkconfig boinc-client on</code
</dt>
<dd>
<code>chkconfig boinc-client on</code>
</dd>
</dl>
&nbsp;&nbsp;&nbsp;-tells Fedora to start the daemon at boot time (but does not start the daemon immediately)
<dl><dt>

<code>service boinc-client stop</code
</dt>
<dd>
<code>service boinc-client stop</code>
</dd>
</dl>
&nbsp;&nbsp;&nbsp;-stops a running daemon
<dl><dt>

<code>service boinc-client start</code
</dt>
<dd>
<code>service boinc-client start</code>
</dd>
</dl>
&nbsp;&nbsp;&nbsp;-starts the daemon
<dl><dt>

<code>service boinc-client restart</code
</dt>
<dd>
<code>service boinc-client restart</code>
</dd>
</dl>
&nbsp;&nbsp;&nbsp;-stops and then restarts the daemon

If you use **sudo** to run these commands you will need to give the full-path name of the command, which means <code>/sbin/chkconfig</code> or <code>/sbin/service</code>.

###Using the GUI
The services GUI provides an easy way to turn the boinc-client service on or off (have it start or not start at boot time), start or stop the service after you have booted or just check if the service is running.

On Fedora 5 with KDE, click Applications -> Administration -> Server Settings -> Services.  On Fedora 9 with KDE, click Applications -> Administration -> Service Management.  Fedora 6, 7, 8 and 10 should be fairly similar to either Fedora 5 or 9.

##Ubuntu/Debian
In Debian-based Linux distributions you use the <code>update-rc.d</code> command to turn a system service (daemon) on or off at boot time.
<dl><dt>

<code>update-rc.d  boinc-client defaults 98</code
</dt>
<dd>
<code>update-rc.d  boinc-client defaults 98</code>
</dd>
</dl>
&nbsp;&nbsp;&nbsp;-tells the system to start the BOINC client as a daemon at boot time
<dl><dt>

<code>update-rc.d boinc-client remove </code
</dt>
<dd>
<code>update-rc.d boinc-client remove </code>
</dd>
</dl>
&nbsp;&nbsp;&nbsp;- tells the system not to start the BOINC client at boot time

See the man page for <code>update-rc.d</code> for more details.

##Gentoo
In Gentoo-based Linux distributions you use the <code>rc-update</code> command to turn a system service (daemon) on or off at boot time.
<dl><dt>

<code>rc-update  add boinc-client default</code
</dt>
<dd>
<code>rc-update  add boinc-client default</code>
</dd>
</dl>
&nbsp;&nbsp;&nbsp;-tells the system to start the BOINC client as a daemon at boot time (after networking support has been enabled)
<dl><dt>

<code>rc-update del boinc-client</code
</dt>
<dd>
<code>rc-update del boinc-client</code>
</dd>
</dl>
&nbsp;&nbsp;&nbsp;- tells the system not to start the BOINC client at boot time

See the man page for <code>rc-update</code> for more details.

##SUSE Linux

In opensuse Linux distributions you use the <code>insserv</code> command to turn a system service (daemon) on or off at boot time.
<dl><dt>

<code>insserv boinc-client</code
</dt>
<dd>
<code>insserv boinc-client</code>
</dd>
</dl>
&nbsp;&nbsp;&nbsp;- tells the system to start the BOINC client as a daemon at boot time
<dl><dt>

<code>insserv -r boinc-client</code
</dt>
<dd>
<code>insserv -r boinc-client</code>
</dd>
</dl>
&nbsp;&nbsp;&nbsp;- removes the BOINC client from the list of services started at boot time

An init script for opensuse is [available](http://rigo.altervista.org/tools/).






