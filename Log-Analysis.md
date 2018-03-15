# Log Analysis

Review the archive server log files to ensure the system is operating properly.



## archivemgmt.log

Each run of the script will add the following header to the log.

```
[Thu Sep 15 01:00:01 UTC 2016][]: rtmarchive Archive Management Script
[Thu Sep 15 01:00:01 UTC 2016][]: Chris Vidler - Dynatrace DCRUM SME, 2016
[Thu Sep 15 01:00:01 UTC 2016][]: Starting
```

Then each AMD will be processed, the process is run with multiple sub-processes so the order of lines in the log can be non-sequential. However there should be a `Processing AMD: name` and matching `Processing AMD: name complete.` line

```
[Thu Sep 15 01:00:01 UTC 2016][amd7test]: Processing AMD: amd7test
[Thu Sep 15 01:00:01 UTC 2016][amde1]: Processing AMD: amde1
[Thu Sep 15 01:00:01 UTC 2016][amde1]: Processing AMD: amde1 complete.
[Thu Sep 15 01:00:01 UTC 2016][amde2]: Processing AMD: amde2
[Thu Sep 15 01:00:01 UTC 2016][amdtest1]: Processing AMD: amdtest1
[Thu Sep 15 01:00:01 UTC 2016][amde2]: Processing AMD: amde2 complete.
[Thu Sep 15 01:00:01 UTC 2016][hsamdtest]: Processing AMD: hsamdtest
[Thu Sep 15 01:00:01 UTC 2016][hs amdtest]: Processing AMD: hs amdtest
[Thu Sep 15 01:00:01 UTC 2016][hsamdtest (AMD)]: Processing AMD: hsamdtest (AMD)
[Thu Sep 15 01:00:01 UTC 2016][hs amdtestspace]: Processing AMD: hs amdtestspace
[Thu Sep 15 01:00:01 UTC 2016][amd7test]: Processing AMD: amd7test complete.
[Thu Sep 15 01:00:02 UTC 2016][hs amdtest]: Processing AMD: hs amdtest complete.
[Thu Sep 15 01:00:02 UTC 2016][hsamdtest (AMD)]: Processing AMD: hsamdtest (AMD) complete.
[Thu Sep 15 01:00:03 UTC 2016][hs amdtestspace]: Processing AMD: hs amdtestspace complete.
[Thu Sep 15 01:00:03 UTC 2016][amdtest1]: Processing AMD: amdtest1 complete.
[Thu Sep 15 01:00:03 UTC 2016][hsamdtest]: Processing AMD: hsamdtest complete.
```


When the script completes it writes the following footer to the log.
```
[Thu Sep 15 01:00:03 UTC 2016][]: rtmarchive Archive Management Script
[Thu Sep 15 01:00:03 UTC 2016][]: Completed in 2 seconds
```

If this footer is missing it indicates the script did not complete - it may still be running, or a previously logged error has prevented it completing.

Non-normal behaviour is tagged with one of the following

```
*** WARNING
*** ERROR
*** FATAL
```

Warning entries are situations where the processing can continue, and are usually temporary things, ensure the warning is not persistent between runs.

Error entries are situations which prevent processing a specific task, but do not prevent the script continuing.  These usually require attention to resolve.

Fatal entries are situations which prevent the script proceeding, these always require attention and will prevent the archive server working as intended.
 
## archiveindex.log

Each run of the script will add the following header to the log.

```
[Thu Mar 15 00:39:17 UTC 2018]: rtmarchive Archive Search Indexer Script
[Thu Mar 15 00:39:17 UTC 2018]: Chris Vidler - Dynatrace DCRUM SME, 2016
[Thu Mar 15 00:39:17 UTC 2018]: Starting
```

Then each AMD in the archive will be processed, the process is run with multiple sub-processes so the order of lines in the log can be non-sequential. However there should be a `Processing AMD: name` and matching `Processing AMD: name Finished` line

```
[Thu Mar 15 00:39:17 UTC 2018]: Processing AMD: amd7test
[Thu Mar 15 00:39:17 UTC 2018]: Processing AMD: 192_168_93_131_443
[Thu Mar 15 00:39:17 UTC 2018]: Processing AMD: amde2
[Thu Mar 15 00:39:17 UTC 2018]: Processing AMD: 192_168_93_188_9091
[Thu Mar 15 00:39:17 UTC 2018]: Processing AMD: 192_168_93_131_443 Finished
[Thu Mar 15 00:39:17 UTC 2018]: Processing AMD: amde1
[Thu Mar 15 00:39:17 UTC 2018]: Processing AMD: amd7test Finished
[Thu Mar 15 00:39:17 UTC 2018]: Processing AMD: amdtest1
[Thu Mar 15 00:39:17 UTC 2018]: Processing AMD: amde1 Finished
[Thu Mar 15 00:39:17 UTC 2018]: Processing AMD: cleanup_test
[Thu Mar 15 00:39:17 UTC 2018]: Processing AMD: HS AMD
[Thu Mar 15 00:39:17 UTC 2018]: Processing AMD: amde2 Finished
[Thu Mar 15 00:39:17 UTC 2018]: Processing AMD: cleanup_test Finished
[Thu Mar 15 00:39:17 UTC 2018]: Processing AMD: HS AMD Finished
[Thu Mar 15 00:39:17 UTC 2018]: Processing AMD: hsamdtest
[Thu Mar 15 00:39:17 UTC 2018]: Processing AMD: hs amdtest
[Thu Mar 15 00:39:18 UTC 2018]: Processing AMD: 192_168_93_188_9091 Finished
[Thu Mar 15 00:39:18 UTC 2018]: Processing AMD: hs amdtestspace
[Thu Mar 15 00:39:18 UTC 2018]: Processing AMD: hsamdtest (AMD)
[Thu Mar 15 00:39:19 UTC 2018]: Processing AMD: hs amdtest Finished
[Thu Mar 15 00:39:20 UTC 2018]: Processing AMD: hsamdtest Finished
[Thu Mar 15 00:39:20 UTC 2018]: Processing AMD: hs amdtestspace Finished
[Thu Mar 15 00:39:21 UTC 2018]: Processing AMD: amdtest1 Finished
[Thu Mar 15 00:39:22 UTC 2018]: Processing AMD: rhel7.3 ver17 beta
[Thu Mar 15 00:39:22 UTC 2018]: Processing AMD: V2017SP2
[Thu Mar 15 00:39:22 UTC 2018]: Processing AMD: vAMD
[Thu Mar 15 00:39:22 UTC 2018]: Processing AMD: V2017SP2 Finished
[Thu Mar 15 00:39:22 UTC 2018]: Processing AMD: vAMD Finished
[Thu Mar 15 00:39:22 UTC 2018]: Processing AMD: hsamdtest (AMD) Finished
[Thu Mar 15 00:39:22 UTC 2018]: Processing AMD: rhel7.3 ver17 beta Finished
```

```
[Thu Mar 15 00:39:22 UTC 2018]: rtmarchive Archive Search Indexer Script
[Thu Mar 15 00:39:22 UTC 2018]: Completed 15 AMDs, 15 years, 34 months, 180 days, totalling 664 files in 5 seconds.
```

If this footer is missing it indicates the script did not complete - it may still be running, or a previously logged error has prevented it completing.


Non-normal behaviour is tagged with one of the following

```
*** WARNING
*** ERROR
*** FATAL
```

Warning entries are situations where the processing can continue, and are usually temporary things, ensure the warning is not persistent between runs.

Error entries are situations which prevent processing a specific task, but do not prevent the script continuing.  These usually require attention to resolve.

Fatal entries are situations which prevent the script proceeding, these always require attention and will prevent the archive server working as intended.