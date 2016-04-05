The workflow that drives the processes for data consumption is a as follows:

### 1. Data pushed from TCEQ
Data from TCEQ is pushed every 15 minutes and ends up in (/home/TCEQ/uploads). A user `tceq` has been setup to allow for the data to flow in.
### 2. Processing files into DB
A cron job for user `ibhworker` processes that data 2 minutes later 

   `3,18,33,48 * * * * perl /home/ibhworker/processTCEQuploads.pl`

   The cron job calls the script located [processTCEQuploads.pl](https://github.com/DataAnalyticsinStudentHands/OldOzoneMap/blob/master/Data%20Consumption/home_ibhworker/processTCEQuploads.pl) in the `ibhworker` home directory (/home/ibhworker/processTCEQuploads.pl).

   1. This script first stores the data from the files in the table `ibh_tceq_push`.
   2. Then it calls a the SQL procedure [ProcessTCEQData](https://github.com/DataAnalyticsinStudentHands/OldOzoneMap/blob/master/Data%20Consumption/SQLProcess/ProcessTCEQData) which converts the data and stores it in a separate table based on year, e.g. `ibh_data_year_2016`
   3. After that it moves the processed file into an archive directory `/home/ibhworker/mnt/tcequploads/processed/`.
   4. Finally, it calls the script [processRedraws.pl](https://github.com/DataAnalyticsinStudentHands/OldOzoneMap/blob/master/Data%20Consumption/home_ibhworker/processRedraws.pl). This script goes over the entries in the year data table and creates a list with all the epochs that are new (redraw = 0). Then the next phase - [Data Interpolation](https://github.com/DataAnalyticsinStudentHands/OldOzoneMap/wiki/Data-Interpolation) starts by calling the script [calculateGrid.php](https://github.com/DataAnalyticsinStudentHands/OldOzoneMap/blob/master/Data%20Consumption/home_ibhworker/calculategrid.php) for all epochs in the list. The script will be called twice with a different parameter to create b0 and b4 splines.
      
_Notes:_

1. There are some manual steps necessary when a new year starts:
   * Create tables in database
   * Create output folders in gridData & generatedContours
   * update [processRedraws.pl](https://github.com/DataAnalyticsinStudentHands/OldOzoneMap/blob/master/Data%20Consumption/home_ibhworker/processRedraws.pl)

2. Step 4 above [processRedraws.pl](https://github.com/DataAnalyticsinStudentHands/OldOzoneMap/blob/master/Data%20Consumption/home_ibhworker/processRedraws.pl) also calls [calculateparamgrid.php](https://github.com/DataAnalyticsinStudentHands/OldOzoneMap/blob/master/Data%20Consumption/home_ibhworker/calculateparamgrid.php). This was meant to be the basis for extension to process parameters beyond ozone (it currently only populates nox grid points to a table in the database).

3. The script [processRedraws_all_timeout.pl](https://github.com/DataAnalyticsinStudentHands/OldOzoneMap/blob/master/Data%20Consumption/home_ibhworker/processRedraws_all_timeout.pl) was created to try out using a timeout to prevent hanging php process. It was not used in the end.

4. Before the TCEQ was pushing data to us, we used to pull. The scripts for processing the pulled data can be found in the [historic_TCEQ_pull](https://github.com/DataAnalyticsinStudentHands/OldOzoneMap/tree/master/Data%20Consumption/historic_TCEQ_pull) folder.

5. There are a couple of additional scripts that had been created over time to run temporary tasks or tests. They can be found in the [temporary_scripts](https://github.com/DataAnalyticsinStudentHands/OldOzoneMap/tree/master/Data%20Consumption/tempory_scripts) folder.
