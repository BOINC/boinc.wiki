In BOINC's web-based job submission systems,
such as [BUDA](BUDA-overview),
users maintain a set of files on the project server;
this is called the user's "file sandbox".

Using a web interface (menu bar: `Job submission / File sandbox`), you can

* upload files to your sandbox
* view the files in the sandbox, including size and MD5
* download files from the sandbox
* delete files from the sandbox.

Sandbox files are not immutable.
You can delete a file,
then upload a different file with the same name.

## Tags

To help organize your files,
you can create a list of textual "tags",
and assign them to files.
For example, you might create tags for

* The type of file: Dockerfile, executable, batch file, and so on.
* The name of the subproject the file is associated with.

The sandbox web interface lets you filter files by tags.

## Implementation notes

Files are stored in a "sandbox directory"
```
<project>/sandbox/<user-id>/
```
When a file is uploaded, its MD5 and size are computed
and stored in a same-named file in
```
<project>/sandbox/<user-id>/.md5/
```

Files are uploaded via a PHP script.
PHP's default max file upload size is 2MB.
To increase this, edit `/etc/php/<version>/apache2/php.ini`, and change, e.g.
```
upload_max_filesize = 1024M
...
post_max_size = 1024M
```

Web-based job submission systems written in PHP
can use a set of utility functions in `html/inc/sandbox.inc`
to enumerate sandbox files, get their paths, and stage them.

When copying a sandbox file, these systems should rename them
with a descriptive and unique names (e.g. include the file's MD5 in the name).