To enable BUDA on your BOINC project:

* In your project's admin web page,
click `Manage application`.
Add an application with name `buda` and description `BUDA`.

* In your project's `apps/` directory, create
```
buda/
    1.0/
        windows_x86_64__docker/
        x86_64-apple-darwin__docker/
        x86_64-pc-linux-gnu__docker/
```

* Download the current version of the Docker wrapper
for each platform and put it in the corresponding directory.

* In each directory, create a file `version.inc` containing
```
<version>
    <file>
        <physical_name>docker_wrapper_windows_x86_64_3.exe</physical_name>
        <main_program/>
    </file>
    <is_wrapper/>
</version>
```
with the filename of the Docker wrapper for that platform.

* In your project's `html/project/project.inc`, add
```
$web_apps = [];
function web_app($appname, $submit_url, $assim_move) {
    global $web_apps;
    $x = new StdClass;
    $x->submit_url = $submit_url;
    $x->assim_move = $assim_move;
    $web_apps[$appname] = $x;
}
web_app("buda", "buda.php", true);
```

* Download and compile the current BOINC code.

* Stop the project.

* Run `bin/upgrade`.

* Run `bin/update_versions`.

* Start the project.
