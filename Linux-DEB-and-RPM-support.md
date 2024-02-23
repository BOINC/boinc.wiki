The purpose of this page is to show the last version of BOINC available for every supported Linux OS

# DEB-based OSs

## Debian

| Supported | Version | Codename | End of vendor support | GLIBC version | Stable | Alpha | Nightly |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ✔️ | 10 | buster | June 2024 | 2.28 | [-](https://boinc.berkeley.edu/dl/linux/stable/buster/) | [7.24.3](https://boinc.berkeley.edu/dl/linux/alpha/buster/) | [7.25.0](https://boinc.berkeley.edu/dl/linux/nightly/buster/) |
| ✔️ | 11 | bullseye | June 2026 | 2.31 | [-](https://boinc.berkeley.edu/dl/linux/stable/bullseye/) | [7.24.3](https://boinc.berkeley.edu/dl/linux/alpha/bullseye/) | [7.25.0](https://boinc.berkeley.edu/dl/linux/nightly/bullseye/) |
| ✔️ | 12 | bookworm | June 2028 | 2.36 | [-](https://boinc.berkeley.edu/dl/linux/stable/bookworm/) | [-](https://boinc.berkeley.edu/dl/linux/alpha/bookworm/) | [-](https://boinc.berkeley.edu/dl/linux/nightly/bookworm/) |

## Ubuntu

| Supported | Version | Codename | End of vendor support | GLIBC version | Stable | Alpha | Nightly |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ✔️ | 20.04 | focal | April 2025 | 2.31 | [-](https://boinc.berkeley.edu/dl/linux/stable/focal/) | [7.24.3](https://boinc.berkeley.edu/dl/linux/alpha/focal/) | [7.25.0](https://boinc.berkeley.edu/dl/linux/nightly/focal/) |
| ✔️ | 22.04 | jammy | April 2027 | 2.35 | [-](https://boinc.berkeley.edu/dl/linux/stable/jammy/) | [7.24.3](https://boinc.berkeley.edu/dl/linux/alpha/jammy/) | [7.25.0](https://boinc.berkeley.edu/dl/linux/nightly/jammy/) |

### Installation:
1. `sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 40254C9B29853EA6`
2. `sudo apt-add-repository deb https://boinc.berkeley.edu/dl/linux/[stable][alpha][nightly]/[Codename] [Codename] main`
3. `sudo apt install boinc-client boinc-manager`
4. `sudo systemctl enable --now boinc-client`

# RPM-based OSs

## Fedora

| Supported | Version | End of vendor support | GLIBC version | Stable | Alpha | Nightly |
| --- | --- | --- | --- | --- | --- | --- |
| ✔️ | 37 | November 2023 | 2.36 | [-](https://boinc.berkeley.edu/dl/linux/stable/fc37/) | [7.24.3](https://boinc.berkeley.edu/dl/linux/alpha/fc37/) |[7.25.0](https://boinc.berkeley.edu/dl/linux/nightly/fc37/) |
| ✔️ | 38 | May 2024 | 2.37 | [-](https://boinc.berkeley.edu/dl/linux/stable/fc38/) | [7.24.3](https://boinc.berkeley.edu/dl/linux/alpha/fc38/) | [7.25.0](https://boinc.berkeley.edu/dl/linux/nightly/fc38/) |
| ✔️ | 39 | November 2024 | 2.38 | [-](https://boinc.berkeley.edu/dl/linux/stable/fc39/) | [-](https://boinc.berkeley.edu/dl/linux/alpha/fc39/) | [-](https://boinc.berkeley.edu/dl/linux/nightly/fc39/) |

### Installation:
1. `sudo dnf install dnf-plugins-core`
2. `sudo dnf config-manager --add-repo https://boinc.berkeley.edu/dl/linux/[stable][alpha][nightly]/[fc37][fc38][fc39]`
3. `sudo dnf config-manager --set-enabled boinc-[stable][alpha][nightly]-[fc37][fc38][fc39]`
4. `sudo yum install boinc-client boinc-manager`
5. `sudo systemctl enable --now boinc-client`

## openSUSE

| Supported | Version | End of vendor support | GLIBC version | Stable | Alpha | Nightly |
| --- | --- | --- | --- | --- | --- | --- |
| ✔️ | 15.4 | December 2023 | 2.31 | [-](https://boinc.berkeley.edu/dl/linux/stable/suse15_4/) | [7.24.3](https://boinc.berkeley.edu/dl/linux/alpha/suse15_4/) | [7.25.0](https://boinc.berkeley.edu/dl/linux/nightly/suse15_4/) |
| ✔️ | 15.5 | December 2024 | 2.37 | [-](https://boinc.berkeley.edu/dl/linux/stable/suse15_5/) | [7.24.3](https://boinc.berkeley.edu/dl/linux/alpha/suse15_5/) | [7.25.0](https://boinc.berkeley.edu/dl/linux/nightly/suse15_5/) |
| ❌  | 15.6 | December 2025 | 2.37 | [-](https://boinc.berkeley.edu/dl/linux/stable/suse15_6/) | [-](https://boinc.berkeley.edu/dl/linux/alpha/suse15_6/) | [-](https://boinc.berkeley.edu/dl/linux/nightly/suse15_6/) |

### Installation:
1. `sudo zypper ar -f https://boinc.berkeley.edu/dl/linux/[stable][alpha][nightly]/[suse15_4][suse15_5][suse15_6] official-boinc-repo`
2. `sudo zypper install boinc-client boinc-manager`
3. `sudo systemctl enable --now boinc-client`