This is instruction on how to set up the options in config.sh file for real-time and retrospective runs. 
There are many config.sh files in RRFS_dev1 branch, which can be used as a start for your won experiments:
* config.sh.3DRTMA_dev1    : 3DRTMA
* config.sh.RRFS_AK_dev1   : RRFS 3-km Alaska hourly cycling
* config.sh.RRFS_dev1      : RRFS 3-km CONUS hourly cycling
* config.sh.RRFS_NA_13km   : RRFS 13km North American domain hourly cycling
* config.sh.RRFS_NA_3km    : RRF 3-km North American domain code start 

# Setup experiment locations

## workflow directory:

The workflow directory can be set by:

* EXPT_BASEDIR="yourOwnSpace"
* EXPT_SUBDIR="RRFS_dev1"

This directory "yourOwnSpace/RRFS_dev1" contents XML, model namelist/configure, links to the fix files, var_defns.sh, and launch_FV3LAM_wflow.sh. You will control the experiment from this directory. You can manually run experiment by:
./launch_FV3LAM_wflow.sh
You can also check the experiment running status through rocotocheck, rocotostatus, and other rocoto command.


## running directory 
The working directory can be set by:

* STMP="yourOwnSpace"  
* RUN="RRFS_dev1"

This decides where to run all the cycles:
  "yourOwnSpace/tmpnwprd/${RUN}"
This is working directory suppose to be purged quite frequently based on the space availability.

## log and product directory 

The log files and grib2 and plot products are located at:
* PTMP="yourOwnSpace"
* NET="RRFS_CONUS"

The log files are in: "yourOwnSpace/com/logs/${NET}/${RUN}.${YYYYMMDD}/${HH}"
The products are in: "yourOwnSpace/com/${NET}/para/${RUN}.${YYYYMMDD}/${HH}"

## archive directory
ARCHIVEDIR="/5year/BMC/wrfruc/rrfs_dev1"


2. Setup real-time and retrospective 


3. type of experiments