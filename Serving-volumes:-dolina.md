The instance dolina serves a dual purpose: serving volumes via NFS and backup.

The computing node timavo mounts three volumes via NFS. The volumes are `libeccio`, `passat`, and `bora`. They are directly
attached (meaning with the ScienceCloud dashboard) to dolina. This is an instance of flavour _2cpu-2ram-tsm_, where tsm
stands for Tivoli storage manager. This is a special flavour that has a licence to run IBM Tivoli, the service for backup
provided by [Zentrale Informatik].

dolina is configured via an Ansible [playbook](https://github.com/medvir/sc-ansible/blob/master/setup.yml#L3 "line 3"),
while the Tivoli configuration must be arranged with people at [Zentrale Informatik].

[Zentrale Informatik]: http://www.id.uzh.ch/de.html