Troubleshooting rtmarchive

## Check logs for operation

Logs are found in `/var/log/rtmarchive`

`rtmarchive.log` details collection activities, check here first.

`archivemgmt.log` details the nightly archival activities, data won't appear in the UI unless this task has run properly

`archivemgmtindex.log` details indexing activities, search won't work unless this task has run properly.

See [Log Analysis](Log-Analysis) for more detail about the log file formats.


## Check for data on disk

Check for AMD named directories and a date based sub-directory structure containing data files in `/var/spool/rtmarchive`

An example directory structure for an AMD named ProdAMD1 would be:
`/var/spool/rtmarchive/ProdAMD1/`

At the AMD level, you'd expect to find, several .lst files, these contain metadata used by rtmarchive for operation and searching.

`confdir.lst` Details all the config files last downloaded from the AMD.

`prevdir.lst` Details all the data files last downloaded from the AMD.

If these two are not present, the collection process has not successfully completed for the AMD.

`currdir.lst` Details the most recently checked list of files available on the AMD. If this file is present it indicates the collection script is either still running, or failed last run.

If the AMD level directory does not exist, the collection process has never run for the AMD, this may be due to either the collection script never running, or the RUM Console query script not running or failing to complete thus the AMD was never discovered.

`uuid.lst` Details the AMDs unique identifier, used internally to determine if an AMD is replaced over it's lifetime.

These additional .lst files indicate the indexing script has successfully run at least once.

`clientips.lst` List of all unique client IP addresses seen by this AMD over its' history.

`serverips.lst` List of all unique server IP addresses seen by this AMD over its' history.

`serverports.lst` List of all unique server ports seen by this AMD over its' history.

`timestamps.lst` List of all intervals that have been recorded by this AMD over its' history.

`softwareservice.lst` List of all software service names seen by this AMD over its' history.

The next level of sub-directories are year based, e.g.

`/var/spool/rtmarchive/ProdAMD1/2016`

`/var/spool/rtmarchive/ProdAMD1/2017`

In these year folders will be month folders, and the same index .lst files (clientips.lst, serverips.lst, serverports.lst, softwareservice.lst, timestamps.lst).

Within each year folder, are month folders (by number), e.g.

`/var/spool/rtmarchive/ProdAMD1/2017/01`

`/var/spool/rtmarchive/ProdAMD1/2017/02`

In the month folders, there will potentially be day sub-directories (by number), and the same index .lst files.  Additionally if the archivemgmt script is running, day based archive files (tar.bz2) and hash checksum files to match (.tar.bz2.sha512). e.g.

`/var/spool/rtmarchive/ProdAMD1/2017/02/01`

`/var/spool/rtmarchive/ProdAMD1/2017/02/02`

`/var/spool/rtmarchive/ProdAMD1/2017/02/03`

`/var/spool/rtmarchive/ProdAMD1/2017/02/04`

`/var/spool/rtmarchive/ProdAMD1/2017/02/ProbeAMD1-2017-02-01.tar.bz2`

`/var/spool/rtmarchive/ProdAMD1/2017/02/ProbeAMD1-2017-02-01.tar.bz2.sha512`

`/var/spool/rtmarchive/ProdAMD1/2017/02/ProbeAMD1-2017-02-02.tar.bz2`

`/var/spool/rtmarchive/ProdAMD1/2017/02/ProbeAMD1-2017-02-02.tar.bz2.sha512`

Day sub-directories will, depending if they've been archived or not yet, contain index .lst files, and raw data and configuration files downloaded from the AMD.

If the five index .lst files are missing the archivemgmtindex script is not running.


## Folder permissions

If no logs or data files are being created but you're sure the cron jobs are running, it may be a directory permissions problem.

rtmarchive user and group needs Read/Write/eXecute permissions on the following directories in order to operate.

`/var/spool/rtmarchive`

`/var/log/rtmarchive`

This can be accomplished with the following commands:

`sudo chown rtmarchive:rtmarchive /var/spool/rtmarchive`

`sudo chown rtmarchive:rtmarchive /var/log/rtmarchive`

`sudo chmod 775 /var/spool/rtmarchive`

`sudo chmod 755 /var/log/rtmarchive`



