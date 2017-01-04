The imported data is interpolated onto grid points that are 1km apart and covers a square area of 140 x 170 km (greater Houston Metropolitan area). The interpolation is based on weighted averages in time and area.

The Data Interpolation is controlled through the [calculateGrid.php](https://github.com/DataAnalyticsinStudentHands/OldOzoneMap/blob/master/Data%20Consumption/home_ibhworker/calculategrid.php) script. The process is run by a mixture of php and Java code and therefore requires the usage of [Java Bridge](http://php-java-bridge.sourceforge.net/doc/index.php). The Java Bridge code runs via Tomcat and is installed as a war file in `/var/lib/tomcat6/webapps/`. There are a couple of php helper scripts involved.

## Description of the Code

### 1. PHP helper scripts

Those scripts are located in `\usr\share\php\ozonemaps\php-helpers` and are doing the following:

[QueryManager.php](https://github.com/DataAnalyticsinStudentHands/OldOzoneMap/blob/master/Data%20Interpolation/usr_share_php/ozonemaps/php-helpers/QueryManager.php) manages essential queries for accessing the database. Since most of the queries to the database require similar tasks (e.g. looking through tables that span across calendar year, get data between particular time etc), keeping them at one place makes them manageable. This script uses [db.php](https://github.com/DataAnalyticsinStudentHands/OldOzoneMap/blob/master/Data%20Interpolation/usr_share_php/ozonemaps/php-helpers/db.php) which handles the connection to the database.

[GridConfig.php](https://github.com/DataAnalyticsinStudentHands/OldOzoneMap/blob/master/Data%20Interpolation/usr_share_php/ozonemaps/php-helpers/GridConfig.php) is used to setup the edges of the area that is covered by the grid as well as the grid points. We are using a step size of 0.01 for latitude and longitude.

[ContourCacheHelper.php](https://github.com/DataAnalyticsinStudentHands/OldOzoneMap/blob/master/Data%20Interpolation/usr_share_php/ozonemaps/php-helpers/ContourCacheHelper.php) contains functions for saving/retrieving grid and contour data files.

[DiscreteBandHelper.php](https://github.com/DataAnalyticsinStudentHands/OldOzoneMap/blob/master/Data%20Interpolation/usr_share_php/ozonemaps/php-helpers/DiscreteBandHelper.php) handles the labels for the discrete band schema currently used for displaying ozone information. The band schemas are setup in [bandconfig.inc](https://github.com/DataAnalyticsinStudentHands/OldOzoneMap/blob/master/Data%20Interpolation/usr_share_php/ozonemaps/php-helpers/bandconfig.inc).

[ResponseHelper.php](https://github.com/DataAnalyticsinStudentHands/OldOzoneMap/blob/master/Data%20Interpolation/usr_share_php/ozonemaps/php-helpers/ResponseHelper.php) handles the creation of data used for the web interface as described in the [API]. It makes use of the [BSplineHelper.php](https://github.com/DataAnalyticsinStudentHands/OldOzoneMap/blob/master/Data%20Interpolation/usr_share_php/ozonemaps/php-helpers/BSplineHelper.php) script which calculates the B-splines.
 
[ParamContourCacheHelper.php] (https://github.com/DataAnalyticsinStudentHands/OldOzoneMap/blob/master/Data%20Interpolation/usr_share_php/ozonemaps/php-helpers/ParamContourCacheHelper.php) and [ParamQueryManager](https://github.com/DataAnalyticsinStudentHands/OldOzoneMap/blob/master/Data%20Interpolation/usr_share_php/ozonemaps/php-helpers/ParamQueryManager.php) are used by [calculateparamgrid.php](https://github.com/DataAnalyticsinStudentHands/OldOzoneMap/blob/master/Data%20Consumption/home_ibhworker/calculateparamgrid.php) in a similar manner as the versions of the scripts only handling ozone.

### 2. Java source code

The Java source code contains the algorithms for the grid point interpolation as well as the contour generation. 

[LatLngDriver.java](https://github.com/DataAnalyticsinStudentHands/OldOzoneMap/blob/master/Data%20Interpolation/Java_src/src/LatLngDriver.java) is the driver code that gets invoked from PHP layer using the PHP Java Bridge. This code instantiates all the necessary classes. 

[Gas.java](https://github.com/DataAnalyticsinStudentHands/OldOzoneMap/blob/master/Data%20Interpolation/Java_src/src/Gas.java) handles the ozone data (loading etc.) and does the interpolation calculations using wind speed and direction.

[Wind.java](https://github.com/DataAnalyticsinStudentHands/OldOzoneMap/blob/master/Data%20Interpolation/Java_src/src/Wind.java) handles the wind data (loading etc.)

[DataScanner.java](https://github.com/DataAnalyticsinStudentHands/OldOzoneMap/blob/master/Data%20Interpolation/Java_src/src/DataScanner.java) is a helper class for reading the input data.

[LatLongInterpolation.java](https://github.com/DataAnalyticsinStudentHands/OldOzoneMap/blob/master/Data%20Interpolation/Java_src/src/LatLongInterpolation.java) used to be the main function when run outside the Java Bridge.

The Java source needs to be compiled and packaged into a jar file. The final jar file has to be moved into the Java Bridge as described in [_note.txt](https://github.com/DataAnalyticsinStudentHands/OldOzoneMap/blob/master/Data%20Interpolation/Java_src/src/_note.txt).

### 3. Tomcat JAR files
For historical reasons we keep all the jar files that have been placed inside the Java Bridge into the folder `/var/lib/tomcat6/webapps/JavaBridgeTemplate621/WEB-INF/lib/` even though only [latlong_testing.jar]() is currently used.

## Description of the algorithm as run by [calculateGrid.php](https://github.com/DataAnalyticsinStudentHands/OldOzoneMap/blob/master/Data%20Consumption/home_ibhworker/calculategrid.php)

The process involves two major steps. First we calculate grid points and then derive contour lines from those grid points. 

The grid points are stored in the database in a table `interpolation_step01_'year'` as well as files in JSONP format in a folder `/home/ibhworker/mnt/gridData`. 

The contour lines are only saved as files in `/home/ibhworker/mnt/generatedcontour`and are the input used by the Drupal module in the web site as well as the mobile Apps to draw the ozone map.

### 1. Calculate Grid Points


### 2. Calculate Contours 
