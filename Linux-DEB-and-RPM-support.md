The purpose of this page is to show the last version of BOINC available for every supported Linux OS

# DEB-based OSs

## Debian

| Supported | Version | Codename | Release date | End of vendor support | GLIBC version | Stable | Alpha | Nightly |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ✔️ | 10 | buster | 6 July 2019 | ❌ June 2024 | 2.28 | [8.2.4](https://boinc.berkeley.edu/dl/linux/stable/buster/) | [8.2.5](https://boinc.berkeley.edu/dl/linux/alpha/buster/) | [8.3.0](https://boinc.berkeley.edu/dl/linux/nightly/buster/) |
| ✔️ | 11 | bullseye | 14 August 2021 | ✔️ June 2026 | 2.31 | [8.2.4](https://boinc.berkeley.edu/dl/linux/stable/bullseye/) | [8.2.5](https://boinc.berkeley.edu/dl/linux/alpha/bullseye/) | [8.3.0](https://boinc.berkeley.edu/dl/linux/nightly/bullseye/) |
| ✔️ | 12 | bookworm | 10 June 2023 | ✔️ June 2028 | 2.36 | [8.2.4](https://boinc.berkeley.edu/dl/linux/stable/bookworm/) | [8.2.5](https://boinc.berkeley.edu/dl/linux/alpha/bookworm/) | [8.3.0](https://boinc.berkeley.edu/dl/linux/nightly/bookworm/) |
| ✔️ | 13 | trixie | 9 August 2025 | ✔️ TBA | 2.41 | [](https://boinc.berkeley.edu/dl/linux/stable/trixie/) | [](https://boinc.berkeley.edu/dl/linux/alpha/trixie/) | [8.3.0](https://boinc.berkeley.edu/dl/linux/nightly/trixie/) |

## Ubuntu

| Supported | Version | Codename | Release date | End of vendor support | GLIBC version | Stable | Alpha | Nightly |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ✔️ | 20.04 | focal | April 23 2020 | ✔️ April 2025 | 2.31 | [8.2.4](https://boinc.berkeley.edu/dl/linux/stable/focal/) | [8.2.5](https://boinc.berkeley.edu/dl/linux/alpha/focal/) | [8.3.0](https://boinc.berkeley.edu/dl/linux/nightly/focal/) |
| ✔️ | 22.04 | jammy | April 21 2022 | ✔️ April 2027 | 2.35 | [8.2.4](https://boinc.berkeley.edu/dl/linux/stable/jammy/) | [8.2.5](https://boinc.berkeley.edu/dl/linux/alpha/jammy/) | [8.3.0](https://boinc.berkeley.edu/dl/linux/nightly/jammy/) |
| ✔️ | 24.04 | noble | April 25 2024 | ✔️ April 2029 | 2.39 | [8.2.4](https://boinc.berkeley.edu/dl/linux/stable/noble/) | [8.2.5](https://boinc.berkeley.edu/dl/linux/alpha/noble/) | [8.3.0](https://boinc.berkeley.edu/dl/linux/nightly/noble/) |

### Installation:
1. `sudo curl -fsSL https://boinc.berkeley.edu/dl/linux/[stable][alpha][nightly]/$(lsb_release -cs)/boinc.gpg | sudo gpg --dearmor -o /etc/apt/keyrings/boinc.gpg`
2. `sudo echo deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/boinc.gpg] https://boinc.berkeley.edu/dl/linux/[stable][alpha][nightly]/$(lsb_release -cs) $(lsb_release -cs) main | sudo tee /etc/apt/sources.list.d/boinc.list > /dev/null`
3. `sudo apt update`
4. `sudo apt install boinc-client boinc-manager`

# RPM-based OSs

## Fedora

| Supported | Version | Release date | End of vendor support | GLIBC version | Stable | Alpha | Nightly |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ✔️ | 37 | November 15 2022 | ❌ November 2023 | 2.36 | [8.2.4](https://boinc.berkeley.edu/dl/linux/stable/fc37/) | [8.2.5](https://boinc.berkeley.edu/dl/linux/alpha/fc37/) |[8.3.0](https://boinc.berkeley.edu/dl/linux/nightly/fc37/) |
| ✔️ | 38 | April 14 2023 | ❌ May 2024 | 2.37 | [8.2.4](https://boinc.berkeley.edu/dl/linux/stable/fc38/) | [8.2.5](https://boinc.berkeley.edu/dl/linux/alpha/fc38/) | [8.3.0](https://boinc.berkeley.edu/dl/linux/nightly/fc38/) |
| ✔️ | 39 | November 11 2023 | ❌ November 2024 | 2.38 | [8.2.4](https://boinc.berkeley.edu/dl/linux/stable/fc39/) | [8.2.5](https://boinc.berkeley.edu/dl/linux/alpha/fc39/) | [8.3.0](https://boinc.berkeley.edu/dl/linux/nightly/fc39/) |
| ✔️ | 40 | April 23 2024 | ✔️ May 2025 | 2.39 | [8.2.4](https://boinc.berkeley.edu/dl/linux/stable/fc40/) | [8.2.5](https://boinc.berkeley.edu/dl/linux/alpha/fc40/) | [8.3.0](https://boinc.berkeley.edu/dl/linux/nightly/fc40/) |
| ✔️ | 41 | October 29 2024 | ✔️ November 2025 | 2.40 | [8.2.4](https://boinc.berkeley.edu/dl/linux/stable/fc41/) | [8.2.5](https://boinc.berkeley.edu/dl/linux/alpha/fc41/) | [8.3.0](https://boinc.berkeley.edu/dl/linux/nightly/fc41/) |
| ✔️ | 42 | April 15 2025 | ✔️ May 2026 | 2.41 | [8.2.4](https://boinc.berkeley.edu/dl/linux/stable/fc42/) | [8.2.5](https://boinc.berkeley.edu/dl/linux/alpha/fc42/) | [8.3.0](https://boinc.berkeley.edu/dl/linux/nightly/fc42/) |


### Installation:
#### For Fedora 37, 38, 39, 40
1. `sudo dnf install dnf-plugins-core`
2. `sudo dnf config-manager --add-repo https://boinc.berkeley.edu/dl/linux/[stable][alpha][nightly]/[fc37][fc38][fc39][fc40]`
3. `sudo dnf config-manager --set-enabled boinc.berkeley.edu_dl_linux_[stable][alpha][nightly]_[fc37][fc38][fc39][fc40]`
4. `sudo rpm --import https://boinc.berkeley.edu/dl/linux/[stable][alpha][nightly]/[fc37][fc38][fc39][fc40]/boinc.gpg`
5. `sudo yum install boinc-client boinc-manager`
#### For Fedora 41, 42
1. `sudo dnf install dnf-plugins-core`
2. `sudo dnf config-manager addrepo --from-repofile=https://boinc.berkeley.edu/dl/linux/[stable][alpha][nightly]/[fc41][fc42]`
3. `sudo dnf config-manager setopt boinc.berkeley.edu_dl_linux_[stable][alpha][nightly]_[fc41][fc42].enabled=1`
4. `sudo rpm --import https://boinc.berkeley.edu/dl/linux/[stable][alpha][nightly]/[fc41][fc42]/boinc.gpg`
5. `dnf5 install boinc-client boinc-manager`

## openSUSE

| Supported | Version | Release date | End of vendor support | GLIBC version | Stable | Alpha | Nightly |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ✔️ | 15.4 | June 09 2022 | ❌ December 2023 | 2.31 | [8.2.4](https://boinc.berkeley.edu/dl/linux/stable/suse15_4/) | [8.2.5](https://boinc.berkeley.edu/dl/linux/alpha/suse15_4/) | [8.3.0](https://boinc.berkeley.edu/dl/linux/nightly/suse15_4/) |
| ✔️ | 15.5 | June 07 2023 | ❌ December 2024 | 2.37 | [8.2.4](https://boinc.berkeley.edu/dl/linux/stable/suse15_5/) | [8.2.5](https://boinc.berkeley.edu/dl/linux/alpha/suse15_5/) | [8.3.0](https://boinc.berkeley.edu/dl/linux/nightly/suse15_5/) |
| ✔️ | 15.6 | June 12 2024 | ✔️ December 2025 | 2.37 | [8.2.4](https://boinc.berkeley.edu/dl/linux/stable/suse15_6/) | [8.2.5](https://boinc.berkeley.edu/dl/linux/alpha/suse15_6/) | [8.3.0](https://boinc.berkeley.edu/dl/linux/nightly/suse15_6/) |

### Installation:
1. `sudo zypper ar -f https://boinc.berkeley.edu/dl/linux/[stable][alpha][nightly]/[suse15_4][suse15_5][suse15_6] official-boinc-repo`
2. `sudo zypper install boinc-client boinc-manager`