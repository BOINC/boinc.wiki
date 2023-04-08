# Canceling jobs

You can cancel jobs in any of three ways:

* Using the [administrative web interface](HtmlOps) (click on **Cancel workunits**).
* Using the utility program **cancel_jobs**; for example,
```
bin/cancel_jobs 100 200
```
  cancels jobs with IDs 100 through 200.
```
bin/cancel_jobs --name WUNAME
```
  cancels the job with the given name.

* Programatically, using the [API function](BackendUtilities) **cancel_jobs()**.
