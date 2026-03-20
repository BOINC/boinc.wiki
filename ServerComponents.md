# What is a project?

A BOINC project consists of the following components:

* A [MySQL database](the-boinc-database)
* A [[project directory]]
* A [[project configuration file]], which specifies [[project options]],
   [daemons](ProjectDaemons), and [[periodic tasks]].

Multiple BOINC projects can exist on the same host.
This can be handy for creating separate projects for testing and debugging.

[[The make_project script]] creates all the above components.
