# Storage Management

By default the archive server will not delete any old data, it will warn you as the available storage space approaches capacity.

The spaceman.sh script runs hourly checking the available storage.

## Configuration

The script is configured internally. Edit the spaceman.sh script directly.

### Thresholds

Specify the warning and critical threshold percentages. default is 20% free space warning, and 10% free space critical. Depending on the size of the available storage these values may be too large. e.g. 20% of 1TB is 200GB.

```
# free space warning and critical thresholds %
WARNPER=20
CRITPER=10
```

Email configuration, the script uses the inbuilt mail command to send email warnings to `EMAILLIST` the senders address can be changed as well `FROM_ADDR`.  The script also logs these messages to syslog so can be monitored by standard Linux log monitoring tool sets.

```
# comma seperated list of recipient email addresses
EMAILLIST="root,admin@example.org"
# sender address
FROM_ADDR="spaceman@rtmarchive"
```

Minimum retention period is specified in years `RETENTION_YEARS` (default 7), however, no data will ever be deleted unless the `AUTO_MANAGE` flag is set to 1 (default 0).

```
# deletions will only occur if space is warning or critical and data exceeds retention time.
# retention period, nothing newer than this will be deleted.
RETENTION_YEARS=7
# enable (1) or disable (0) automatic space cleanup
AUTO_MANAGE=0
```

## Automatic Clean Up.

The archive can self manage storage space, if the `AUTO_MANAGE` flag is set (see above), and the oldest data in the archive is older than the retention period `RETENTION_YEARS` (see above) and the amount of free space is at or below the `WARNPER` threshold (see above).  Only if all three of these requirements are meant will data be purged from the archive, oldest first.

If any of the above requirements aren't met no data will be removed from the archive. You may still run out of storage! Receiving a warning or critical email still needs to be addressed.

The script will clean up only entire months or years exceeding the retention period. So the archive may retain a few extra days more than the retention period specifies.

If the clean up is triggered, all data exceeding the retention period will be deleted, not just enough to return above the WARNPER threshold.

e.g.  It's March 2018 and your archive has data from the following years in it.

* 2010
* 2011
* 2012
* 2013
* 2014
* 2015
* 2016
* 2017
* 2018 (to March)

The clean up process will delete all data from
* 2010
* And January and February from 2011


