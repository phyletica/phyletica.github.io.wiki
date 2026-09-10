# Phyletica Lab Box folders

We have two shared Box folders we use in the Phyletica Lab:

1.  `phyletica`
2.  `phyletica-data-backup`

The purpose of this page is to set guidelines for how to use these shared
folders.
If you are interested in accessing these folders from the command line,
[check out this page](Rclone-Box-Access)

## The data backup folder

### The folder's purpose

The purpose of the `phyletica-data-backup` folder
is for backing up project-related data and files.
This is meant to be a safe "read-only" location for
backing up data.
So, we copy things we want to backup into the folder,
and if we need to work with files we backed up previously,
we copy them from this folder to somewhere else to work on them.
We never want to change the files in this folder.

### What types of data are appropriate for the data backup folder?

### The schema for backing up data

The basic schema for backing up data to our shared folder is a project folder,
with a "core-backup" and "convenience-backup" folder inside.
For an example, you can look at the *Pseudotriton RADseq* project folder:

-   `pseudotriton-rad`
    -   `core-backup`
    -   `convenience-backup`

The `core-backup` folder is meant to hold the core data for the project.
For a RADseq project, this should include:

-   The raw data returned by the sequencing facility
-   Sample barcodes and I7 indices (all info needed to demultiplex sequences)
-   The demultiplexed sequence reads
-   Digital copies of your lab notebook
-   Data archive info (e.g., Sequence Read Archive identifiers)
-   Sample data about all the individuals included in the sequence data. This
    should include collection data and museum ID numbers (or field ID Numbers
    if museum ID numbers are not available).
-   Any assocated lab data (E.g., DNA extraction concentrations)

These are the core data that will never change.

The `convenience-backup` folder is for large files created during the
downstream of the project.
These files can be recreated from the core data, but it might take a long time
to create them, so, we keep copies of them in the convenience-backup folder to
save time if we ever need to go back to them.
For a RADseq project, this could include the assembly outputs of Stacks or
iPyrad, for example.
These are not the core data, but would be a pain in the butt to reproduce.

## How does the backup folder relate to reproducible practices?

I strongly encourage you to use Git to version-control your projects.
However, Git is not great for very large or non-text files;
it's not designed for these.
So, I encourage you to use Git to form the infrastructure for your project.
The git repository should contain all the code and information needed
to process and analyze the data for the project.
However, if your data or some of the analysis outputs are too large for git,
those files should be housed in Box.

Essentially, you (or anyone else) should be able to:

1.  Clone your git repo.
2.  Copy the untracked core data from Box to a designated place within your
    repo. Note, some of the core data you do want to include in your repo
    (e.g., sample barcodes in TSV/CSV format for a RAD seq project).
    You should only need to copy the core data that are too big for Git.
3.  Reproduce your results using info/code in the repo.


## The "phyletica" folder

The purpose of this folder is for us to freely share and modify any other
information!
Stuff in this folder can be changed and even deleted.
In fact, I encourage you to update/delete any info you find in there that is
out of date and no longer relevant.
