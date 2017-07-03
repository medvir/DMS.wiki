This instance is a Ubuntu 16.04LTS distribution on a `16cpu-64ram-hpc` flavour. Its primary use is by members of the group to perform analysis on HTS data. For example, metagenomics run sequenced on MiSeq are analysed with [VirMet](http://github.com/ozagordi/VirMet/). For this reason, all samples from our group are saved here in `/data/MiSeq/MiSeqOutput`.

## The volume only instance: dolina

The partitions `/data` and `/analyses` are physically attached on `dolina` and then mounted via NFS on timavo. This allows dolina to be backed up with Tivoli, operation for which a special flavour is required for licence reasons.

### TODO: write ansible information