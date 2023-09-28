BOINC was originally designed as a batch processing system:
you submit jobs, they run (independently of one another)
and eventually they finish.

Some potential uses of volunteer computing don't fit this model.
They may require that their apps run simultaneously,
and perhaps that they communicate directly with each other.
Examples include MPI-type parallel apps
and distributed machine learning.

BOINC's 'sporadic application' mechanism is designed to support these types of systems,
and to allow them to coexist with batch processing.

