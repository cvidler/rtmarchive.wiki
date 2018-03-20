# Recovering data from the archive

*In this document, CAS and ADS are referred to together as CAS, if any ADS specific requirement is needed, it will be noted.* 

## 1. Build/Clear a CAS for processing the data

The CAS keeps the time stamp of the latest data it has processed, it can not process any data before that time stamp. So to process older data you need a new unused CAS, or to clear the database on an existing CAS (beware of doing this so you don't destroy production data).

Any CAS you build should be configured the same as your other CASes so the processing rules and other configuration like the Business Unit definitions and Site/location configuration is the same - so the recovered data will be processed and presented the same as your production data.

If you are re-purposing an already built CAS, the `CLEAR DATABASE` command from the commands console can be used to clear all the data, but not configuration from the CAS database. This will allow you to re-use an existing CAS, note all data will be permanently destroyed. **Don't do this to a CAS that is part of a cluster**.

[[img/clear_database.png]]

## 2. Build a data set to recover

Connect to the archive server's web interface (e.g. http://archiveserver/ or https://archiveserver/), and use the AMD/date tree on the left side, to select an AMD and the dates to restore data from, you can choose only a single AMD and one or more whole days (recovering only part of a day is not supported).  The single AMD limit is because the CAS can not process data from multiple AMDs coming from the one source (the archive server) as there's no way for the CAS to differentiate the data.  We can instead build multiple data sets one per AMD you want to recover data from.

[[img/archive_navigation.png]]

**Note:** The archive server (as the AMDs and CAS do) works on GMT/UTC time, the dates and times displayed are not converted - because the archives created are full days on UTC midnight.  When choosing a day to recover, you may need to select two days to cover a full day for your time zone.

### 2.1 Navigate to day to recover

Navigate the AMD list, click the AMD you want, then navigate to the date you want to recover, clicking on the year, month, and day.

Once a day is selected, click the `Add to dataset` link to start creating a archive data set, or add to the one in progress.

[[img/add_to_dataset.png]]

### 2.2 Create the data set

Once you have all the days you want to recover added to the list, click the `Add to archive AMD` link.  This will take some time, as in the background the archive server will find, and extract the archive files you've selected to a temporary location, and configure the web server to be a archive AMD (to present the data to a CAS).

[[img/create_recovery_amd.png]]

Once complete the archive server will display the details required for you to add this archive AMD to the CAS.  You'll need to know:

- Archive server IP address  
All the archive AMDs are run by the archive server, so the same IP address will be used.
- Port  
The RUM Console and CAS won't let you add two AMDs with the same IP address and port, so the archive server will give you a different port for each one.
- Logon
- Password  
A random logon/user name and password will be created for each archive AMD and uniquely identifies the data set, this is used by the archive server to ensure the correct data set is used when the CAS queries the archive server. 

[[img/recovery_amd_details.png]]

### 2.3 Repeat

If you need to recover more than one AMD of data, repeat the above steps to build a data set for each AMD.

## 3. Configure archive AMD in CAS

Once your archive AMDs have been created, you need to add them to the CAS so the data can be processed.

### 3.1 Pause processing on the CAS.

Pause all processing on the CAS so you have time to add all the archive AMDs.  This prevents the CAS starting processing and moving the data time stamp and preventing data from other archive AMDs being processed.

Use the command console and enter the command `DATA PROCESSING CONTROL` in the window that displays, click the `Stop Processing` button.  The CAS will now not process any data until told to start again. The upper limit will be set to 1/1/1970 00:00:00 UTC, this prevents any data being processed, any data will be newer than that.

[[img/stop_processing.png]]

### 3.2 Add archive AMDs

The archive AMDs can be added to a CAS in two ways, using RUM Console as per usual procedure, or directly to the CAS.  The direct option has some benefits.

- Keeping the archive AMDs out of the RUM Console prevents any accidents adding an archive AMD to the wrong CAS (e.g. a production CAS), 
- Prevents the RUM Console connecting to and alerting on the archive AMDs (they don't provide all the same functionality as a real AMD so the RUM Console will complain about the lack of configuration and status functionality).
- reduces change control requirements, as the RUM Console is not affected.

It is however a more manual process.

#### 3.2.1 RUM Console

Use the normal procedure to add an AMD to the RUM Console, using the details from the archive server.

Then use the RUM Console CAS configuration page to assign the archive AMDs to the CAS, and publish the change.

#### 3.2.2 CAS Direct

Using the command console, run the command `PROBE SHOW ALL`, the window displayed will show any existing probes, remove them using the `remove` link next to each one.

[[img/remove_probe.png]]

Use the `Add probe` button to add each archive AMD.

[[img/add_probe.png]]

Enter the details for the archive AMD from the archive server.

[[img/probe_details.png]]

Click the `Execute` button to add the archive AMD to the CAS.

Repeat the above steps for each archive AMD.


### 3.3 Re-enable processing on the CAS

Once all the archive AMDs have been added, you can allow the CAS to start processing the data.

Using the DATA PROCESSING CONTROL functionality, you can tell the CAS to only process a subset of the recovered data, e.g. if you are only interested in a partial day (a few hours), you can tell the CAS where to start process (set the lower limit, see 3.3.1) and where to stop processing (upper limit, see 3.3.2), or just enable processing and do all the data in the archive AMDs data set (see 3.3.3). 

#### 3.3.1 Set processing lower limit

**Optional**  
Due to the UTC time used by DC RUM and the archive server, you may have many hours of data before the day you want to start recovery of. You can save processing time by skipping this unwanted data. On the DATA PROCESSING CONTROL window find the time stamp of the period you want to start processing from and click the `Skip to` link next to it, this will tell the CAS to start processing from this interval, all preceding intervals will be discarded.

**Note:** The time stamps displayed here are converted to your browsers time.

[[img/lower_limit.png]]

Once selected, the intervals prior are greyed out (will not be processed once processing is started). Note the time stamp for the lower limit interval is displayed in the header.

[[img/lower_limit_set.png]]

#### 3.3.2 Set upper limit

**Optional**  
You may also have data after the recovery time you want, this can be limited by clicking on the time stamp itself, this will prevent the CAS processing any further than this new upper limit.

Using the command console, run the command `DATA PROCESSING CONTROL`, then find and click the time stamp where you want the CAS to stop processing.

[[img/upper_limit.png]]

**Note:** Setting the upper limit will allow the CAS to start processing immediately. Set the lower limit first if you want to use a lower limit. You will be unable to recover any older intervals once processing is started.

[[img/upper_limit_set.png]]

#### 3.3.3 Start processing

Using the command console, run the command `DATA PROCESSING CONTROL`, and click the `Unset upper limit` button, the CAS will now start processing the available data from the archive AMDs.

[[img/unset_upper_limit.png]]

The CAS will take some period of time to process the available data, this depends on a number of factors including, the amount of archive data to process (number of AMDs and days selected), and the processing performance of the CAS (CPU/memory/database performance). The progress can be monitored with the usual CAS processing and performance reporting. 

## 4. Post-processing

Once the CAS has processed all the data from the archive AMDs, the data will be available for analysis and export as per usual CAS functionality.

The current data time stamp on the CAS will not change as long as no newer data is made available to it via other archive AMDs with newer data, or real AMDs.  So the data will stay 'as-is' forever.

If new data is made available the CAS will continue processing and the recovered archive data may then be aggregated and aged out of the database by the CAS if newer data is ever made available to the CAS.

You may want to pause processing (see 3.1 above) to ensure the data can not be aggregated or aged out.

## 5. Clean up

### 5.1 CAS

Without new data to process the CAS will remain unchanged.  You can elect to clear the database on it, and use it for another archive recovery, or shut down/destroy it when it is no longer needed.

### 5.2 Archive Server

The temporary space used by the archive AMDs can take a lot of storage space (this is detailed next to each archive AMD in the web user interface), when no longer needed, you can free up the space by clicking the `Remove dataset from recovery AMD` link, this will remove the configuration from the web server, and and delete the temporary data - the archived data is not altered.

[[img/remove_dataset.png]]

