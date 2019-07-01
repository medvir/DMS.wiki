Each MiSeq sequencer is controlled by a computer running an old Windows version. Illumina software writes output files in directories named `YYMMDD_M0abcd_0efg_000000000-hijkl`, whose meaning is the following:

- `YYMMDD` is the date as in 170703;
- `M0abcd` corresponds to the machine name, so MiSeq 1 is `M01274` and MiSeq 2 is `M02081`;
- `0efg` is a counter of runs on each machine;
- `hijkl` corresponds to the cartridge name used in the run.

This unique way of defining a MiSeq run becomes important in registering, retrieving, and mapping the samples in openBIS.

## Scripts present

### [`backup_script.sh`](https://github.com/medvir/DMS/blob/master/MiSeqScripts/backup_script.sh)

This executes a backup to `virologysrv10`, our backup server, that is triggered with a cronjob starts automatically every Sunday night. This machine is itself backed up with Tivoli.

To setup the cronjob, the file `BackupScripts⁩/backup_cronjob` needs to be copied to the sbsuser's home directory:  
MiSeq1: `/cygwin/home/sbsuser/`  
MiSeq2: `/cygwin64/home/sbsuser/`  

Run `crontab backup_cronjob` from within cygwin to replace the current crontab. Verify if it worked by listing the crontabs with `crontab -l`.

**The log file must be checked before deleting old runs** (`/cygdrive/c/Users/sbsuser/DMS/BackupScripts/backup.log`).

### [`SampleSheet2openBIS.sh`](https://github.com/medvir/DMS/blob/master/openBIS/SampleSheet2openBIS.sh)

Triggered by a shortcut on the desktop, it performs a more complex action.

First of all, it expects sample sheets created with one of the [templates](https://github.com/medvir/DMS/tree/master/Templates) present in the repo. These templates define if samples must be registered in openBIS and copied to `timavo`. The rule is that all samples by our group are registered in openBIS, and that all samples except resistance testing are copied to `timavo` for further analysis. 

Then, based on the information found in the sample sheet, it registers samples in openBIS by syncing relevant files to the `datamover` server. See the [dedicated page](https://github.com/medvir/DMS/wiki/Samples-registration:-datamover) on this matter.

## cywgin shortcut from desktop icon

As explained in this [question](https://stackoverflow.com/questions/12206190/cygwin-ssh-shortcut-from-windows-desktop) one has to create a shortcut on the desktop and then, in the "Property" field  
`C:\cygwin\bin\mintty.exe -i /Cygwin-Terminal.ico /bin/bash -l -c "script_to_run.sh"`

In our case it's (same for MiSeq1 and MiSeq2):  
`C:\cygwin64\bin\mintty.exe -e /bin/sh -l -c ' /cygdrive/c/Users/sbsuser/DMS/openBIS/SampleSheet2openBIS.sh &>> /cygdrive/c/Users/sbsuser/DMS/openBIS/backup2timavo.log'`  

For troubleshooting, the log file (`/cygdrive/c/Users/sbsuser/DMS/openBIS/backup2timavo.log`) can be checked.