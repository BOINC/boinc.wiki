This is a cookbook for creating a BOINC server on Ubuntu 18.04.
Currently (Nov 2023) this doesn't work on Ubuntu 20.04 or later
because of Python2 issues; we'll fix this soon.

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
The root password is the boincadm password.

Set up the boincadm account as you like.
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

Update apt:
```
sudo apt update && sudo apt upgrade -y
sudo snap refresh
```
then install these packages:
```
sudo apt-get -y install git
sudo apt-get -y install mysql-server
sudo apt-get -y install libmysqlclient-dev
sudo apt-get -y install apache2
sudo apt-get -y install autoconf
sudo apt-get -y install pkg-config
sudo apt-get -y install libtool
sudo apt-get -y install libcurl4-openssl-dev
sudo apt-get -y install python
sudo apt-get -y install python-pip
sudo apt-get -y install python-dev
sudo apt-get -y install libapache2-mod-php
sudo apt-get -y install php-mysql
sudo apt-get -y install php-cli
sudo apt-get -y install php-gd
sudo apt-get -y install php-xml
```
Install the Python2 MySQL interface:
```
pip install -U pip
pip install MySQL-python
```

## Configure MySQL

Run the script to secure MySQL:

```
sudo mysql_secure_installation
    validate passwords: yes
        set password to foobar99
    remove anon users: yes
    disallow remote root: yes
    remove test database: yes
    reload: yes
```
Then create a MySQL identity for the boincadm user:
```
sudo mysql
CREATE USER 'boincadm'@'localhost' IDENTIFIED BY 'foobar99';
GRANT ALL ON *.* TO 'boincadm'@'localhost';
```
See [more info on this](https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-20-04).

Check that MySQL is working:
```
mysql -u boincadm -p
(type foobar99)
show databases;
^D
```
## Configure Apache

The BOINC server runs partly as web code,
which runs as the Apache user (www-data),
and partly as programs that run as boincadm.
These need to share files.
To avoid permissions problems we put both
users in the same group;
all files are created with group RW access.

Put www-data in the boincadm group:
```
sudo usermod -a -G boincadm www-data
```
Enable CGI:
```
sudo a2enmod cgi
sudo systemctl restart apache2
```
Check that Apache is working by opening a web browser (in the VM)
and visiting```http://localhost```

## Download and build BOINC server software

Download the software:
```
git clone https://github.com/BOINC/boinc.git
```
Build it:
```
cd ~/boinc
./_autosetup
./configure --disable-client --disable-manager
make
```
The compile will produce lots of compiler warnings; ignore them.

## Create a BOINC project

```
cd ~/boinc/tools
./make_project --db_passwd foobar99 --url_base http://a.localhost test
```
This will show something like this:
```
Creating project 'test' (short name 'test'):
   PROJECT_ROOT = /home/boincadm/projects/test/
   PROJECT_HOST = BOINC
       URL_BASE = http://a.localhost/
  HTML_USER_URL = http://a.localhost/test/
   HTML_OPS_URL = http://a.localhost/test_ops/
        KEY_DIR = /home/boincadm/projects/test/keys/
        DB_NAME = test
        DB_HOST =

Continue? [Y/n]
```
('BOINC' is the name of the host, specified when you created the VM.)

Enter 'y'.

```make_project``` does two things:

* It creates a database (named 'test' in this case).
* It creates a tree of files rooted at ```~/projects/test```.
This is called the 'project directory'.

The project directory will contain a file 'test.readme'
telling you what to do next:
```
cd ~/projects/test
vi test.readme
```

The items include:

* Change the Apache configuration to enable the project's web pages:
```
sudo cp test.http.conf /etc/apache2/sites-enable
sudo apache2ctl restart
```

* Add a crontab entry to run a periodic script:
```
crontab -e
add the line:
0,5,10,15,20,25,30,35,40,45,50,55 * * * * cd /home/boincadm/projects/central ; /home/boincadm/projects/central/bin/start --cron

```
* Initialize the project's database:
```
bin/xadd
```
* Protect the admin web interface

```
cd ~/projects/test/html/ops
htpasswd -c .htpasswd boincadm
```
Check this by going to ```http://localhost/test_ops``` in Firefox.

* Add web page content

```
cd ~/projects/test/html/project
vi project.inc
... replace text for PROJECT and COPYRIGHT_HOLDER
```
Check this by going to ```http://localhost/test``` in Firefox.

## Project control

To start and stop the project:
```
cd ~/projects/test
bin/start
bin/stop
```
To delete a project:
```
mysql -u boincadm -p
drop database test;
^D

cd ~/projects
rm -r test
sudo rm /etc/apache2/sites-enabled/test.httpd.conf
crontab -e
   (remove line for test)
```

To upgrade a project to the latest BOINC code:
```
cd ~/boinc
git pull
./configure --disable-client --disable-manager
make
cd tools
upgrade test
```

You can create multiple BOINC projects on the same server.
They just have to have different names.

## Make an account on your BOINC project

Point Firefox to ```http://localhost/test/.
Click on 'Join'.
Enter a name, email address, and password.

## Install the BOINC client

```
sudo add-apt-repository --remove ppa:costamagnagianfranco/boinc
sudo apt-get install boinc
```
Then:
* Run the BOINC manager.
* Go to the Advanced view.
* Select Add Project.
* Enter ```http://a.localhost/test/```.
(The 'a.' is needed because the manager
won't accept urls not containing a period.)
* Enter the email address and password of the account you just created.

## Create an app

We'll create a test application called 'uppercase'.
It reads a file called 'in', converts its text to uppercase,
and writes the result to a file called 'out'.
It also computes for 20 seconds.

In Firefox, go to the admin web page: ```http://localhost.test_ops```.
Click 'Manage applications'.
Add an application with name 'uppercase' and description 'Uppercase'
(or whatever you want).

Input and output templates are XML files
that describe the app's input and output files.
```
cd ~/projects/test
cp ~/boinc/apps/uppercase_in templates
cp ~/boinc/apps/uppercase_out templates
```

Each app has a 'validator' (which checks the correctness of output files)
and an 'assimilator' (which processes the output files).

In this case we'll use a validator that
accepts all results as correct,
and an assimilator that moves the output files to
a directory ```test/sample_results```.

Add this to projects/test/config.xml, in the ```<daemons>``` section:
```
<daemon>
    <cmd>sample_trivial_validator --app uppercase</cmd>
</daemon>
<daemon>
    <cmd>sample_assimilator --app uppercase</cmd>
</daemon>
```

## Create an app version

An app can have versions for different platforms.
Here we'll just create a version for Linux on Intel 64-bit.

Create the following directory structure:
```
projects/
    test/
        apps/
            uppercase/
                1.0/
                    x86_64-pc-linux-gnu/
```
Then
```
cd ~/projects/test/apps/uppercase/1.0/x86_64-pc-linux-gnu
cp ~/boinc/apps/uppercase .
cp ~/boinc/apps/version.xml .
```

Create the app version:
```
cd ~/projects/test
bin/update_versions
```

This will give some security warnings related to code signing; enter Y.

## Submit and run a job

BOINC projects generally process thousands or millions of jobs a day,
and these jobs are created by 'work generator' programs.
In this demo we'll create jobs one at a time
using a command-line script.

```
cd ~/projects/test
vi infile
    (add some mixed-case text)
bin/demo_submit uppercase infile
    (this prints a job name)
```
Go to BOINC Manager.
In the Projects tab, select the test project and click Update.
Go to the Tasks tab and verify that a job is running.
Wait for it to finish.

In the terminal window:
```
bin/demo_query <jobname>
```
It should say that the job is done,
and show you its output.

## Next steps

Congratulations!
You created a BOINC project and used it to process a job.
The next steps:

* Use a server machine that's visible on the Internet,
has a domain name, and uses Secure Socket Layer (SSL).

* Use your own applications,
and make app versions for Windows and Mac as well as Linux.

* Develop your own validators and assimilators for these apps.

* Develop software to generate lots of jobs.

* Get volunteers: publicize your project,
or register it on Science United.
