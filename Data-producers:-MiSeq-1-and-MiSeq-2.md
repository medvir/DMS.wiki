Each MiSeq sequencer is controlled by a computer running an old Windows version. Illumina software writes output files in directories named `YYMMDD_M0abcd_0efg_000000000-hijkl`, whose meaning is the following:

- `YYMMDD` is the date as in 170703;
- `M0abcd` corresponds to the machine name, so MiSeq 1 is `M01274` and MiSeq 2 is `M02081`;
- `0efg` is a counter of runs on each machine;
- `hijkl` corresponds to the cartridge number used in the run.

This unique way of defining a MiSeq run becomes important in registering, retrieving, and mapping the samples in openBIS.

## Scripts present

### [`backup2nc.sh`](https://github.com/medvir/DMS/blob/master/MiSeqScripts/backup2nc.sh)

This is triggered by a double-click on a desktop icon and starts an `rsync` to `virologysrv04` (the old _number cruncher_). Backup to `virologysrv10`, our backup server, starts automatically every Sunday night. These two machines are themselves backed up with Tivoli.

### [`SampleSheet2openBIS.sh`](https://github.com/medvir/DMS/blob/master/openBIS/SampleSheet2openBIS.sh)

Also triggered by another shortcut on the desktop, it performs a more complex action.

First of all, it expects sample sheets created with one of the [templates](https://github.com/medvir/DMS/tree/master/Templates) present in the repo. These templates define if samples must be registered in openBIS and copied to `timavo`. The rule is that all samples by our group are registered in openBIS, and that all samples except resistance testing are copied to `timavo` for further analysis. 

Then, based on the information found in the sample sheet, it registers samples in openBIS by syncing relevant files to the `datamover` server. See the [dedicated page](https://github.com/medvir/DMS/wiki/Samples-registration:-datamover) on this matter.

## cywgin shortcut from desktop icon

As explained in this [question](https://stackoverflow.com/questions/12206190/cygwin-ssh-shortcut-from-windows-desktop) one has to create a shortcut on the desktop and then, in the "Property" field  
`C:\cygwin\bin\mintty.exe -i /Cygwin-Terminal.ico /bin/bash -l -c "script_to_run.sh"`