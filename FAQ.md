### A sequencing run was completed, but it doesn't appear in openBIS browser

This can be due to a multitude of reasons.

The first place to look into is the backup log files on the MiSeq computer where the run was sequenced. Launch Cygwin and
look for error messages in the log file `backupt2timavo.log` in the home directory. Some error messages are simply due to
the fact that for some files it was impossible to set the creation date correctly. If files were correctly copied into `datamover`, connect from MiSeq computer with `ssh ozagor@datamover`. This should work passwordless as public keys have
been set up. No directory should still be present in `~/data/outgoing/`; when file `.MARKER_is_finished_directory_name`
is created they are moved to the openBIS dropbox. Some information can be found by looking into files `/tmp/datamover_daemon.err` and `/tmp/datamover_daemon.log`, but if this is not resolutive, openBIS team should be
contacted as they have the possibility to monitor the dropbox.


### I need to register a run and its samples again

Sometimes there are errors in the sample sheet that result in wrong demultiplexing. In these cases, one has to delete all
samples from openBIS in the browser and register again.

Select all relevant samples in the experiment MISEQ_SAMPLES (click on the first, then Shift + click on the last) and
delete them. If the project is RESISTANCE, delete also the samples in experiment RESISTANCE_TESTS. Finally, delete the
run from MISEQ_RUNS. Then go to Trash and empty it selecting "Delete permanently".  
**WATCH OUT**: be extra careful in deleting everything from the relevant MiSeq run. Sample names are unique and trying to
register a sample with a name already present will result in an error.

Then go to the MiSeq computer where the run was sequenced and identify the root folder of the run. This is
`/cygdrive/d/Illumina/MiSeqOutput/YYMMDD-MiSeq_run_name` (in Cygwin, while in Windows Explorer it is `D:\Illumina\...`).
Delete the hidden file `.UPLOADED_RUN` from this folder. Double-click on the desktop icon "backup2timavo" again,
wait a few minutes and check in openBIS browser again.

### How can I download a fastq file stored in openBIS?

Go to MISEQ_SAMPLE --> Data Sets --> click on the code --> click on the folder with the sample identifier --> click on the
fastq.gz file

### How can I download multiple data files?

The answer might be found in the openBIS documentation under [downloading of data using CIFEX](https://wiki-bsse.ethz.ch/display/openBISDoc/openBIS+User+Documentation#openBISUserDocumentation-DownloadingofdatausingCIFEX).

### What do I do if I get an error message?

It depends on the error message.