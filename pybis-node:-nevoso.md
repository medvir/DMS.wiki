Since the beginning of this project, our goal has been to have an automated pipeline for the registration, storing,
analysis, and annotation of our sequencing data. This makes everything more traceable, as opposed to the manual
uploading and annotation of fastq files. In the [page on datamover](Samples-registration:-datamover) we have seen how
samples are automatically registered in openBIS after a MiSeq run has completed. Here we will describe how a script
running on nevoso (an instance owned by us) maps samples and analyses fastq files from resistance test with MinVar,
uploading the results.

## Setting up the instance

As for the other instances, this is included in an Ansible [playbook](https://github.com/medvir/sc-ansible/blob/master/setup.yml#L245).

## Script

The script [`mapping_pybis_script.py`](https://github.com/medvir/DMS/blob/master/openBIS/mapping_pybis_script.py) performs
a mapping of all samples found in our space.

#### Token 

When launched, the script will look for a token and, if not found, it will ask for the password. Once a connection is
established, the token is saved and it is valid for a certain period of time (probably 24 hours). If the token is used
again during this period, its validity is extended.

### Mapping

The script iterates over all projects and maps samples present. The mapping is made easier by the naming scheme we have
in our MiSeq samples. Given the id of a MISEQ_SAMPLE, _e.g._ `170623_M02081_0218_000000000-B4CPG-1`, the id of the run is,
necessarily, `170623_M02081_0218_000000000-B4CPG_RESISTANCE` if we are in project RESISTANCE,
`170623_M02081_0218_000000000-B4CPG_METAGENOMICS` if we are in project METAGENOMICS and so on.

### MinVar analysis

Once the mapping is finished, the scripts continues with the analysis. First, it lists all samples in experiment
RESISTANCE_TEST. For each sample, then, it retrieve its parent (that will be of type MISEQ_SAMPLE), downloads the dataset
and runs MinVar. Finally, it attaches MinVar results to the RESISTANCE_TEST sample.

### v3seq analysis

On HIV-1 samples, [v3seq](https://github.com/ozagordi/v3seq) is invoked too.