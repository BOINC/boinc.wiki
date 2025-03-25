The vboxwrapper is used to make [Vbox apps](VboxApps).

## Premade vboxwrapper executables

Windows:

x64: [vboxwrapper_26210_windows_x86_64.exe](https://boinc.berkeley.edu/dl/vboxwrapper_26210_windows_x86_64.exe)

Mac OS X:

x64: [vboxwrapper_26210_x86_64-apple-darwin](https://boinc.berkeley.edu/dl/vboxwrapper_26210_x86_64-apple-darwin)

Linux:

x64: [vboxwrapper_26210_x86_64-pc-linux-gnu](https://boinc.berkeley.edu/dl/vboxwrapper_26210_x86_64-pc-linux-gnu)

x86: [vboxwrapper_26210_i686-pc-linux-gnu](https://boinc.berkeley.edu/dl/vboxwrapper_26210_x86_64-pc-linux-gnu)

# Release notes

## version 26210 (24 March 2025)

- If sandboxed (vboxwrapper is running as unprivileged user)
create projects/Virtualbox as the VBox 'profile directory' where log files go.
See [#6116](https://github.com/BOINC/boinc/pull/6116)

## version 26208 (Nov. 2024)
### Fixes

- fix bug that caused VB version detection to fail via [#5556](https://github.com/BOINC/boinc/pull/5556) by [@davidpanderson](https://github.com/davidpanderson)
- handling of outdated vboxmanage command options via [#5587](https://github.com/BOINC/boinc/pull/5587) by [@computezrmle](https://github.com/computezrmle)
- Report TIMEOUT from vbm_popen via [#5585](https://github.com/BOINC/boinc/pull/5585) by [@computezrmle](https://github.com/computezrmle)
- Add race mitigation lock to vboxwrapper via [#5571](https://github.com/BOINC/boinc/pull/5571) by [@computezrmle](https://github.com/computezrmle)
- Fix possible endless loop via [#5598](https://github.com/BOINC/boinc/pull/5598) by [@computezrmle](https://github.com/computezrmle)
- Fix 'File name too long' on Darwin via [#5608](https://github.com/BOINC/boinc/pull/5608) by [@computezrmle](https://github.com/computezrmle)
- vboxwrapper: don't create projects/virtualbox via [#5658](https://github.com/BOINC/boinc/pull/5658) by [@davidpanderson](https://github.com/davidpanderson)
- Set virtualbox vrde-property via [#5823](https://github.com/BOINC/boinc/pull/5823) by [@computezrmle](https://github.com/computezrmle)
- Revised heartbeat check via [#5864](https://github.com/BOINC/boinc/pull/5864) by [@computezrmle](https://github.com/computezrmle)
- Heartbeat checks deal with time leaps via [#5866](https://github.com/BOINC/boinc/pull/5866) by [@computezrmle](https://github.com/computezrmle)

### Enhancements

- Replace deprecated VBoxManage command via [#5542](https://github.com/BOINC/boinc/pull/5542) by [@computezrmle](https://github.com/computezrmle)
- Avoid compiler warning in vboxwrapper.cpp via [#5547](https://github.com/BOINC/boinc/pull/5547) by [@computezrmle](https://github.com/computezrmle)
- Update is_extpack_installed via [#5820](https://github.com/BOINC/boinc/pull/5820) by [@computezrmle](https://github.com/computezrmle)
- Remove unused launch_vboxvm() via [#5842](https://github.com/BOINC/boinc/pull/5842) by [@computezrmle](https://github.com/computezrmle)

## version 26207 (Dec. 2023)

* Add options for sharing slot and project directories.
* Add option for wrapping sporadic app

Downloads:

* [Win/x64](https://boinc.berkeley.edu/dl/vboxwrapper_26207_windows_x86_64.exe)
* [Linux/x64](https://boinc.berkeley.edu/dl/vboxwrapper_26207_x86_64-pc-linux-gnu)  (built with old libc; will work on old systems).

## version 26206 (Nov. 2022)

* "list hdds" is replaced with "showhdinfo ..." to avoid race condition.
* minor security fixes

Downloads:

* [Win/x64](https://boinc.berkeley.edu/dl/vboxwrapper_26206_windows_x86_64.exe.zip)
* [Linux/x64](https://boinc.berkeley.edu/dl/vboxwrapper_26206_x86_64-pc-linux-gnu)
* [Mac OS](https://boinc.berkeley.edu/dl/vboxwrapper_26206_x86_64-apple-darwin.zip)

## version 26204 (June 2022)

* Added support for multiattach mode (avoid copying VM image to each slot dir).
* Remove support for the COM interface to VBox on Windows. This broke with each VBox release, and was no more reliable than using the cmdline script supplied by VBox.
* Make sata/IntelAHCI the default virtual disk controller (recommended by Vbox); make controller type and model configurable.
* Makes VRAM size and virtual graphics adapter type configurable via vbox_job.xml
* Forward CMOS clock setting (localtime/UTC) from the host to VirtualBox guests
