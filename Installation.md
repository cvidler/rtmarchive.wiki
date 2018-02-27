# Planning

rtmarchive collects and stores vast amounts of data, ensure there is sufficient storage available so the system won't run out of storage - and have the prematurely discard older data. 

The as installed data storage location is `/var/spool/rtmarchive`.  It is recommended to either have this location be it's own volume, or be a NFS mounted share to a storage server. This allows for expansion of this storage space in future to be done in a controlled fashion.



# Installation

Using yum or rpm (i.e. the standard RedHat tool set), install the RPM package for the rtmarchive code.

RHEL/CentOS 7:
`yum install packagename.rpm`

Alternatively:
`rpm -Ui packagename.rpm`

The rpm package when installed with perform the following tasks

* copy scripts to `/opt/rtmarchive`
* create data storage location `/var/spool/rtmarchive`
* Copy default configuration files to `/etc`
* Create a new local user `rtmarchive`
* Create cron jobs to schedule the various rtmarchive scripts.

See the page [Initial Configuration](Initial-Configuration) for required next steps.
