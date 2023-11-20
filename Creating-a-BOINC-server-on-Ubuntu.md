This is a cookbook for creating a BOINC server on Ubuntu 18.04.

## Setting up an Ubuntu VM using VirtualBox

You can run Ubuntu in a VM on a Windows, Mac, or Linux desktop system.
Skip this step if you're running Ubuntu on a cloud node or on bare hardware.

* Install VirtualBox 7.0 from virtualbox.org
* Download the Ubuntu 18.04 .iso from ubuntu.org
* Create a VM; instructions are [here](https://ubuntu.com/tutorials/how-to-run-ubuntu-desktop-on-a-virtual-machine-using-virtualbox#1-overview).
Name it 'BOINC' or whatever you want.
Give it at least 4 GB RAM, 1 CPU, and 25 GB disk.
Create a user named 'boincadm', with a password of your choice.
* Start the VM (this takes a few minutes)

## Set up account

Log in as boincadm.  Give it sudo access:
```
su
adduser boincadm sudo
su boincadm
```
The root password is same as boincadm.

Set up the account as you like.
I append this to .bashrc:
```
alias rm='rm -i'
alias cp='cp -i'
alias mv='mv -i'
```
and put this in .vimrc:
```
set ai
set ts=4
set expandtab
```

## Install packages

Do this to update apt:
```
sudo apt update && sudo apt upgrade -y
sudo snap refresh
```
then install these packages:
```
```