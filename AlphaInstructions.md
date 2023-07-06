# BOINC client software testing

Because of the diversity of computer hardware and software,
we rely on volunteers to test the BOINC client software.
We call this the Alpha test project, though it's actually more like beta/release testing.

## Becoming an Alpha tester

The BOINC testing program helps us find and fix bugs in the BOINC software before we release it to the public.
Testing is vital to the success of BOINC.
We ask that testers:

* spend about 1 hour per month doing testing;
* run experimental versions of BOINC that may crash or cause jobs to fail.
* assist in troubleshooting via phone or email if needed.

If you are OK with this and want to help test BOINC,
send email to [David Anderson](ProjectPeople),
and we'll give you an account in the BOINC Alpha test project
(this is a BOINC project but it never has jobs; don't attach your client to it).

Testers must subscribe to the [boinc_alpha email list](https://groups.google.com/a/ssl.berkeley.edu/d/forum/boinc_alpha).
(You don't need to be a tester to subscribe to this list).

## When to test

Periodically (every few months, sometimes more) we'll send an announcement on the email list,
asking alpha testers to download and test a specific new release of BOINC.
Please try to report test results within a few days of receiving the email.

## Installing test software

For Windows, Mac, and Linux,
download test software from the [BOINC download page](https://boinc.berkeley.edu/download_all.php?dev=1).


More info on Android testing is [here](AndroidBoincTesting).

## How to test

See [the set of test cases](https://boinc.berkeley.edu/alpha/test_matrix.php).
For each release, please do all the General tests,
and as many of the other tests as your time and computer environment permit.

If you experienced problems with BOINC that are not covered by any of these tests,
please post to the [boinc_alpha email list](https://groups.google.com/a/ssl.berkeley.edu/d/forum/boinc_alpha).

The client software under test may have bugs that wipe out tasks in progress,
so consider using a different data directory when you install the test software.

## How to report test results

Report results through the [web-based interface](https://boinc.berkeley.edu/alpha/test_form.php).
You must log in to the [BOINC Alpha project](https://boinc.berkeley.edu/alpha/)
to report test results.

## How to report bugs

In addition to reporting negative test results,
we strongly encourage you to
[submit detailed bug reports](ReportBugs).

If you're not sure whether something is a problem, post to the boinc_alpha@ssl.berkeley.edu email list.

If a problem persists across multiple releases,
you can submit bug reports to [Github BOINC Issues](https://github.com/BOINC/boinc/issues).

## Resources

Windows users: if you have install/uninstall problems, you may need to use the
[Microsoft fix problems website](https://support.microsoft.com/en-us/help/17588/fix-problems-that-block-programs-from-being-installed-or-removed), that allows you to remove troublesome installations.
