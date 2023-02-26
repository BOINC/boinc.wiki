DEPRECATED - USE MEDIAWIKI

# Problems installing BOINC #installing

* [The installer failed](TroubleshootClient/Install).
* The installation completed, but BOINC doesn't work.
   * Jump to the troubleshooting section for the error given by BOINC.

# BOINC won't start

* [BOINC gives an error](TroubleshootClient/Startup) when run from the command line.
* BOINC doesn't [run at startup](AutoStart).

# Problems while running BOINC

If BOINC isn't working properly, there are two places to look for problems:

## Preferences

Often, BOINC will be working as expected, but simply not doing what you want. Some preference settings will stop BOINC from doing work entirely. Check the [messages](#Messages) if this is the case. Otherwise, [review your preferences](GlobalPrefs) looking for settings that may cause the problem you see. As a last resort, reset your preferences to the defaults.

## Messages

BOINC logs many messages informing you what is happening. If BOINC isn't running properly, there should be an error message shown in the [message log](ManagerAdvanced#messages-tab).

Use the [error reference](ErrorReference) to diagnose and fix the problem based on the error message.

# Problems attaching to a project #attaching

*Check your account name and password and try again*::
 If your account name contains unusual characters, you may get this error even though you typed the name correctly. Rename your account to use [WikiPedia:ASCII] only, then try again. Once you have attached successfully, you can reset the account name to the original value.

*Project temporarily unavailable*::
 If you try to attach to a project that's down, you'll get this error. Wait a while, then try again.

*Network communication failure*::
 This means BOINC can't do any communication at all. Check the common [network problems](TroubleshootClient/Network).

# BOINC is crashing
Crashes are rare, and if you are unlucky enough to experience a crash (or repeated crashes) then the developers would like to learn from them and help you if possible. First, check for outstanding crash problems, then use the instructions for [reporting crashes](ReportBugs).

*Open tickets for crash bugs* ([[TicketQuery(status=new|assigned|reopened&keywords~=crash&order=priority,count)]])
[[TicketQuery(status=new|assigned|reopened&keywords~=crash&order=priority)]]

*BOINC Manager crashed*::
 [BOINC Manager](wiki:Manager) may crash with an error message, or it may simply vanish. If an error message is displayed, try to write it down.

*The core client crashed*::
 Usually when the [core client](CoreClient) crashes, BOINC Manager will show a "not connected" error.

# Further Help

If you have a problem with a particular project, go to the 'Questions and Answers' area of the project's web site. You may find the solution to your problem. If not, post it there, and you'll get help from other users. If the problem persists, use the BOINC Manager to '[reset](ManagerAdvanced#projects-tab)' that project. This will erase any tasks in progress and start from scratch. 

If these troubleshooting steps don't solve your problem:

    * [Talk with a Help Volunteer](/help.php)
    * Refer to the [FAQ Service](BOINC)(http://boincfaq.mundayweb.com/)
    * Browse [other BOINC-related web sites](/links.php#info)
    * Check out the [BOINC message boards](/dev/)

# Report a Bug

If all else fails, you may need to [report a bug](ReportBugs). Bug reports are *not* for general troubleshooting. Please discuss the bug on the [BOINC message boards](/dev/) and gather as much information as you can before submitting your report.