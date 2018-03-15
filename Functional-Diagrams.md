# Functional Diagrams

## Script - rtmarchive.sh

rtmarchive.sh is scheduled to run hourly via a cron job, and it reads the current list (`/etc/amdlist.cfg`) of AMDs to collect from and spawns sub-processes of archiveamd.sh to perform the actual data collection.

[[https://github.com/cvidler/rtmarchive/blob/master/docoimgs/rtmarchive.svg]]
[Full Size](https://raw.githubusercontent.com/cvidler/rtmarchive/master/docoimgs/rtmarchive.svg?sanitize=true)

## Script - archiveamd.sh

Called by rtmarchive.sh to collect all the new (since last collection) data and configuration files from an AMD.

[[https://github.com/cvidler/rtmarchive/blob/master/docoimgs/archiveamd.svg]]
[Full Size](https://raw.githubusercontent.com/cvidler/rtmarchive/master/docoimgs/archiveamd.svg?sanitize=true)

## Script - queryrumc.sh

Scheduled nightly at midnight local time to query the configured RUM Console servers (`/etc/rumc.cfg`) to create a list of AMDs to be used by rtmarchive.sh. 

The script can be called directly to test the validity of the RUM Console connection configuration.

The script can also be called directly with the `-e` parameter to encrypt a RUM Console user password for use in the `/etc/rumc.cfg` configuration file.

[[https://github.com/cvidler/rtmarchive/blob/master/docoimgs/queryrumc.svg]]
[Full Size](https://raw.githubusercontent.com/cvidler/rtmarchive/master/docoimgs/queryrumc.svg?sanitize=true)

## Script - spaceman.sh

Scheduled hourly, checks available free disk space and reports (email and syslog) when passing thresholds. Optionally will delete data exceeding the retention period to free up storage space.

[[https://github.com/cvidler/rtmarchive/blob/master/docoimgs/spaceman.svg]]
[Full Size](https://raw.githubusercontent.com/cvidler/rtmarchive/master/docoimgs/spaceman.svg?sanitize=true)

## Script - archivemgmt.sh

Scheduled at 0100GMT, iterates the archive extracting index metadata and compressing the raw data to save storage (the raw data compresses very well to typically <10% original size).

[[https://github.com/cvidler/rtmarchive/blob/master/docoimgs/archivemgmt.svg]]
[Full Size](https://raw.githubusercontent.com/cvidler/rtmarchive/master/docoimgs/archivemgmt.svg?sanitize=true)

## Script - archivemgmtindex.sh

Scheduled at 0300GMT, aggregates and updates the search index metadata.

[[https://github.com/cvidler/rtmarchive/blob/master/docoimgs/archivemgmtindex.svg]]
[Full Size](https://raw.githubusercontent.com/cvidler/rtmarchive/master/docoimgs/archivemgmtindex.svg?sanitize=true)

## Scheduling - crontab

System utility 'cron' controls the scheduling of the various scripts that make up the archive server.

[[https://github.com/cvidler/rtmarchive/blob/master/docoimgs/scheduling.svg]]
[Full Size](https://raw.githubusercontent.com/cvidler/rtmarchive/master/docoimgs/scheduling.svg?sanitize=true)

## Web UI

The web interface provides the user interface to the archive, including the ability to search the archive, and start the process of creating a recovery data set. The web interface also handles the 'playback' of the recovery data set to a DC RUM CAS.

[[https://github.com/cvidler/rtmarchive/blob/master/docoimgs/webui.svg]]
[Full Size](https://raw.githubusercontent.com/cvidler/rtmarchive/master/docoimgs/webui.svg?sanitize=true)
