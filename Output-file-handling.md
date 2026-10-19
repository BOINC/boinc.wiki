BOINC has three paradigms for handling output files.

A given app uses one of these paradigms;
it's determined by what assimilator it uses.
The file `html/project/remote_apps.inc` has a list of apps,
saying which paradigm they use (should make this JSON).

In all cases, output files have physical names like
```
batch_2181__job_orb_id_499250_to_499299_0_r1933309611_0
```
(This is `<wu_name>_<instance>_r<rand>_<seqno>`; the rand prevents spoofing)

... and are uploaded to the upload hierarchy.

## Stream paradigm

* The assimilator leaves output files in the upload hierarchy.
* The transitioner sets FILE_DELETE_READY.
* The file_deleter deletes files.

## Batch-collect paradigm

So called because we collect the output files of a batch
in a dedicated directory.

The two assimilators
* `tools/batch_collect_assimilate.py` (script-based)
* `sched/batch_collect_assimilator.cpp` (standalone)
Do the same thing: they moves output files of the canonical instance to
```
<project>/results/<batchid>/
```
giving them names like
```
batch_2177__job_orb_id_449550_to_449599__file_output.json
```
(`batch_<batchid>__<wu_name>__file_<log_name>`)

... which are designed to be comprehensible to the user
(no MD5 or random stuff).

* The assimilator triggers transition of the WU.
* The transitioner sets WU and result FILE_DELETE_READY.
* The file deleter deletes input files and output files of extra instances;
it doesn't find output files of the canonical result.

This is used in BUDA and (on BOINC Central) in the web-based Autodock interface.

Use `get_output3.php` (RPC or web) for downloading either

* A specific output file of a specific job instance, or
* A .zip or .tar of the output files of all the canonical instances of a batch.

Note: when downloading the (potentially huge) output of a batch,
the tar option pipes the output directly into the output stream;
the download starts immediately, and no disk space is used.

## Batch-static paradigm

Assimilators leave output files in the upload hierarchy.
Use `get_output2.php` (RPC or web) for downloading output files or zips.
