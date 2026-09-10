# Best practices for backing up data

To keep this page more concrete,
I will focus on backing up RADseq data.
However, the basic idea of these best practices apply to all types of data.

## Backup raw data to Box ASAP

As soon as possible after your receive your data, back it up to our shared
data-backup Box folder along with all the relevant associated data (see next
section).

Please see
[this page](Rclone-Box-Access)
for how to use rclone to copy large data to Box
and
[this page](Using-the-Phyletica-Box-Folders)
for how to organize your data.

## Associated data to inlcude with raw sequence data

The data that should be backed up with your raw seqeuence data inlude:

-   All info needed to demultiplex the raw data (sample barcodes, I7 indices,
    etc.)
-   The demultiplexed sequence reads
-   Sample data about all the individuals included in the sequence data. This
    should include collection data and museum ID numbers (or field ID Numbers
    if museum ID numbers are not available).
-   Digital copies of your lab notebook
-   Any assocated lab data (E.g., DNA extraction concentrations)

## Archive your data ASAP

As soon as you have your data demultiplexed,
submit it to the appropriate archival location
with an embargo in place.
The [Sequence Read Archive (SRA)](https://www.ncbi.nlm.nih.gov/sra/docs/submitportal/)
will be the best archive for most of our seqeuncing data.
Most archival locations, like the SRA, allow you to embargo your data until
after you finish the project.

The benefits of doing this early include:

1.  All the relevant information you need to submit is the most fresh in your
    mind when you've just demultiplexed all the data.
    It's a big pain to try to dig up/remember all this info many months later
    when you are getting ready to submit your manuscript.
2.  It creates a very safe, secure, permanent backup of your data.
    Box is great, but it has some weaknesses, so it's best not to have all your
    eggs in that one basket.
    Also, AU could decide to stop using Box at any point and the data are only
    accessible to current students/employees.
    That isn't a short-term risk, but will you be able to access the Box data
    in 5 or 10 years, or after you leave AU?
    An archive like the SRA ensures you will always have access to the data.

## Keep a project Git repo

Use Git to track all aspects of the project that you can.
Git doesn't work well with large data files,
so use Box and the SRA to house those,
but all the info and scripts needed to reproduce your results
from the SRA/Box data should be tracked in your repo with good documentation.
Think of the project's Git repo as your lab notebook for all the work you do
outside the lab.
By the way, please keep digital copies of your lab notebook in the project's
backup folder on Box.

For more about this subject, please checkout
[this section of the wiki](Using-the-Phyletica-Box-Folders#how-does-the-backup-folder-relate-to-reproducible-practices).
