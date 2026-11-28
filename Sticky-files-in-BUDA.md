```
Generalized input files in BUDA

Current design:
    input
        all files are contained in the batch desc (.zip) file.
        On submission, we unzip the batch desc
        and move input files (w/ unique names) to download hier
    output
        in validation, move canonical outputs
        from upload hier to to results/ID/.
        other files remain in the upload hier
    retire
        delete input, output files from hierarchies
        remove results/ID/
    the auto-retire mechanism ensures that all files are eventually deleted

New features:

sticky files
    scenario: submitter has a few (< 10) GB-scale files, e.g. LLM files.
        each file is used by lots of jobs
    Goals:
    a) the file doesn't get deleted from client when the job is over,
        and doesn't get deleted from server when batch is retired.
    b) Once the file is not used anymore
        (either explicitly by job submitters, or by timeout)
        it gets deleted from clients and server.
    c) the file doesn't get copied to the slot directory for each job
        (use links to project dir)
    d) A given file could be used by different submitters;
        there should be only one copy (on server and clients)

Remote files
    Input files are served from somewhere other than the project
        (e.g. a content distribution network)

Compression
    Input files are gzipped on the network

locality scheduling
    scenario: thousands of 10MB-scale files, each job uses one or more
    (like Einstein@home)
    need stickiness, also some form of locality scheduling:
        jobs are preferentially sent to hosts
        that already have their input files.
    Caveat: we need to ensure that new jobs
        (which use files that no host has) get sent.
    Simple way to do this:
        use scaled 'time in shmem' as a component of score.

Note: we currently have an old system (from the Condor integration)
    where DB tables (job_file and batch_file_assoc)
    keep track of files and batch associations.
    These aren't useful here.  They don't address
    - stickiness
    - multiple job submitters
    - sandbox names
    ... and they require file immutability, which we don't have in BUDA.

proposed design
    new DB tables
        sticky_file: represents an existing sticky file
            user ID of original creator
            MD5 (unique)
            size
            gzip_size
            physical name
            URL (if remote)
        sticky_file_ref: represents a reference from a batch to a sticky file
            user ID
            sticky_file ID
            batch ID
            create time
            input file name
            sandbox name

    batch submission
        a batch desc can contain (in shared_input_files, or in job dir)
            entries named <in_name>.toml
            The contents of the file is a TOML doc that can have

            sandbox_name = "foo"
            sticky = true
            url = "https://foo"

        on submission: for each sticky file in batch desc
            if no sticky_file
                copy file to download dir
                create sticky_file DB record
            create sticky_file_ref DB record

    web UI for managing sticky files
        show list of sticky files
            show list of references
        let user 'release' them if no incomplete batches
            deletes sticky_file in DB, file in download hier

    auto-delete (periodic task)
        for each sticky_file
            if no reference in X months, and no incomplete batches
                delete SFD and file
    scheduler
        cleanup
            get list of sticky files on server
            tell client to delete files not on list
            enable this with <sticky_db/> in config.xml
        job dispatch (locality scheduling)
            job score:
                increment by X*(file size) for each sticky file the client has
                    Include files in WUs we're about to send
                increment by Y*(time in shared mem)
                    favor WUs that have been in shmem a while
                    (e.g. because they have new sticky files)
                make X and Y configurable
            enable this with <locality_db/> in config.xml
            Issue:
                apps can have sticky files and not need locality scheduling
                The above gives these apps priority; need to fix

    Notes
        If we're going to use the file sandbox to stores 1000s of files,
        we might want to make it hierarchical,
        or at least 1 level of hierarchy.
        Or maybe add 'tags'.
        Also: allow uploading lots of files at once.
```
