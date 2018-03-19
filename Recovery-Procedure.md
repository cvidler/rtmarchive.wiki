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

Once a day is selected, click the `Add to dataset` link to start creating a recovery data set, or add to the one in progress.

[[img/add_to_dataset.png]]

### 2.2 Create the data set

Once you have all the days you want to recover added to the list, click the `Add to archive AMD` link.  This will take some time, as in the background the archive server will find, and extract the archive files you've selected to a temporary location, and configure the web server to be a recovery AMD (to present the data to a CAS).

[[img/create_recovery_amd.png]]

Once complete the archive server will display the details required for you to add this recovery AMD to the CAS.  You'll need to know:

- Archive server IP address  
All the recovery AMDs are run by the archive server, so the same IP address will be used.
- Port  
The RUM Console and CAS won't let you add two AMDs with the same IP address and port, so the archive server will give you a different port for each one.
- Logon
- Password  
A random logon/user name and password will be created for each recovery AMD, this is used by the archive server to ensure the right data set is used when the CAS queries the archive server. 

[[img/recovery_amd_details.png]]

### 2.3 Repeat

If you need to recover more than one AMD of data, repeat the above steps to build a data set for each AMD.

## 3. Configure recovery AMD in CAS

Once your recovery AMDs have been created, you need to add them to the CAS so the data can be processed.

### 3.1 Pause processing on the CAS.

Pause all processing on the CAS so you have time to add all the recovery AMDs.  This prevents the CAS starting processing and moving the data time stamp and preventing data from other recovery AMDs being processed.

Use the command console and enter the command `DATA PROCESSING CONTROL` in the window that displays, click the Stop Processing button.  The CAS will now not process any data until told to start again.

[[img/stop_processing.png]]

### 3.2 Add recovery AMDs







