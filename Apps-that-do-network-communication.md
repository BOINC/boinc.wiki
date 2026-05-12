BOINC apps may need to do network communication,
either sporadically or constantly; e.g.

* Docker apps (on startup) need to download images
or install libraries over the net.
* Apps (e.g. LHC@home) may need to download files from project servers.
* Parallel distributed computing apps need to do
constant peer-to-peer communication.

Such network communication may be
* impossible, because the host is disconnected
* suspended, because user time-of-day preferences or
'suspend network' GUI command.

BOINC provides mechanisms to handle these situations.
In particular:

* If the host is disconnected, and some app needs to communicate,
the user gets a 'please reconnect' notice.
* If communication is suspended, and some app need to communicate,
the user gets a 'please enable network' notice.

This document describes what apps need to do in order to support this.

In the current implementation, a job that's waiting for
the network is not suspended or exited.
Hence processors may become idle during network outages.
We could fix this, but it would be a bit complex
(e.g. we'd need to avoid having an unbounded number of suspended jobs).

## Honoring "don't use network" requests

An app can learn when communication is suspended
by calling [boinc_get_status()](StatusApi)
and checking for `BOINC_STATUS::network_suspended` in the result.
It should do this prior to network communication,
and periodically (e.g. 10 sec) during lengthy communication.
In these cases, the app should call `boinc_need_network()`
to tell the client that they need to communicate.

## Requesting network connection

If the app needs to do network communication
and it appears that there is no network connection
(e.g. `gethostbyname()` fails for a valid name) then:

* Call `boinc_need_network()`. This will alert the user that a network connection is needed.
* Periodically call `boinc_network_poll()` until it returns zero.
* Do whatever communication is needed.
* When done, call `boinc_network_done()`. This enables the hangup of a modem connection, if needed.

```c
void boinc_need_network();
int boinc_network_poll();
void boinc_network_done();
```

## Reporting network usage

If the app does significant network I/O, it should periodically call
```c
void boinc_network_usage(double sent, double received);
```
This reports the cumulative number of bytes sent and received
in the current run of the program
(not since the beginning of the job).

This allows volunteers' "Transfer at more X MB per Y days"
preferences to be enforced.

## Getting proxy info

If the host is using a proxy (HTTP or SOCKS5),
the app must use that info in order to communicate.
It can get it using [get_init_data()](StatusApi).

# Implementation

Client->app: the heartbeat message includes

* a `suspend_network` flag,
set if time-of-day or GUI network suspension.
* a `network_available` flag

App->client: the `app_progress` message includes a `want_network` flag.
The client keeps track of what jobs have sent this.

GUI->client: there is a `network_available()` GUI RPC.
This is sent when the user clicks 'Retry pending transfers' in
the Manager.
When it receives this, the client (in addition to retrying
file transfers) sends `network_available` status to jobs
that want network.

API library: maintains flags `want_network` and `have_network`
(which actually just means that network is not suspended).

API calls:
* `boinc_need_network()`: sets `want_network`, clears `have_network`.
* `boinc_network_poll()`: returns not `have_network`.
* `boinc_network_done()`: clears want_network.
