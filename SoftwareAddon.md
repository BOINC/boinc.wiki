# APIs for add-on software

BOINC provides APIs for  various types of applications and web sites
that interact with BOINC components:

* [Client GUIs](GuiRpc): Applications that control local or remote BOINC clients.
* [Credit statistics web sites](CreditStats): Web sites showing credit information (project totals, user/team/country leaderboards) based on daily XML feeds of statistics data from BOINC projects.  The XML format is documented [here](XmlStats).
* [Account managers](AccountManagement): Web sites that let BOINC users create and manage accounts on multiple projects.
* [Aggregate credit statistics](StatsXml): Web RPCs for getting cross-project credit data for hosts, teams and users.
* [Web RPCs](WebRpc): These interfaces let a program or web site obtain information about projects, and create/edit entities (users, teams, hosts) on projects.
* [Local editing of preferences](PrefsOverride): This mechanism lets you write programs for local editing of preferences.
* APIs for [remote job submission](RemoteJobs), [management of input files](RemoteInputFiles), and [fetching output files](RemoteOutputFiles).
* [Cross-project user identification](CrossProjectUserId)
* [Keywords](DesignKeywords)
* [Specialized download pages](DownloadInfo)

Check [the index of add-on software](https://boinc.berkeley.edu/addons.php) before writing anything (it may already exist).
The index has instructions for submitting new add-ons.
