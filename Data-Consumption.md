The workflow that drives the processes for data consumption is a as follows:

1. Data from TCEQ is pushed every 15 minutes and ends up in (/home/TCEQ/uploads). A user `tceq` has been setup to allow
2. A cron job for user `ibhworker` processes that data 2 minutes later 

   `3,18,33,48 * * * * perl /home/ibhworker/processTCEQuploads.pl`

   The cron job calls a script located in the `ibhworker` home directory (/home/ibhworker/processTCEQuploads.pl).


3. MYSQL stored procedure (processTCEQdata)
4. processRedraws.pl (interpolations)
      i - calculates Grids and Contours (calculateGrid.php writes files and updates database)
      ii - calculateParamGrid - for parameters beyond ozone (should be basis for expansion; currently only updates database)




Manual steps when new year starts:
* Create table in database
* Create output folders in gridData & generatedContours
* update processRedraws.pl

_Notes:_

Before the TCEQ was pushing data to us, we used to pull. The scripts for processing the pulled data can be found in [here](https://github.com/DataAnalyticsinStudentHands/OldOzoneMap/tree/master/Data%20Consumption/historic_TCEQ_pull).
