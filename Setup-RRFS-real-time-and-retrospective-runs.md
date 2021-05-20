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


# Use group cycldef to construct cycles
The current workflow uses groups to control which task should be in certain cycle (run time).

## groups and tasks

We have defined 10 groups and here is a list of the group:

*   INITIAL_CYCLEDEF: cycle to generate cold start initial condition, you should see tasks get_extra_ics and make_ics in this cycle.
*   BOUNDARY_CYCLEDEF: cycle to generate boundary condition, you should see tasks get_extra_lbcs and make_lbcs in this cycle.
*   BOUNDARY_LONG_CYCLEDEF: same as BOUNDARY_CYCLEDEF but will generate longer boundary conditions based on the setup
*   PREP_COLDSTART_CYCLEDEF: cycle to build FV3LAM model run directory and stage cold start files from the same cycle for INPUT, task is "prep_clodstart"
*   PREP_WARMSTART_CYCLEDEF: cycle to build FV3LAM model run directory and stage warm start files from the past 6 cycles for INPUT, task is "prep_warmstart"
*   ANALYSIS_CYCLEDEF: cycle to conduct GSI analysis, cloud analysis, preparing radar tten; tasks include: process_radar_ref, process_lghtning, process_bufr, anal_gsi, radar_ref2tten, cldanl_nonvar.
*   FORECAST_CYCLEDEF: cycle to run fv3lam; tasks include run_fcst, python_skewt, clean
*   POSTPROC_CYCLEDEF: cycle to run postprocess; tasks include run_post, run_ncl, run_ncl_zip
*   POSTPROC_LONG_CYCLEDEF: same as POSTPROC_CYCLEDEF but add more post-process tasks
*   ARCHIVE_CYCLEDEF: cycle to run archive

## setup cycles using CYCLEDEF and related parameters
The setup of CYCLEDEF is decided by experiment target and available data. We will discuss this topic in three sections: analysis and forecast; prepare initial and boundary; postprocess
### analysis and forecast
The analysis and forecast are center of the whole system. When we talk about this part, we assume the boundary and cold start initial conditions are always available and we are not thinking how to provide the products yet.

The following option set the data assimilation interval:

* DA_CYCLE_INTERV="1"

It can be 1 to 6 but usually set to 1 or 3 for hourly cycle and 3 hourly cycle. The cold start only test does not use this parameter.
After you set cycling frequency, you need to set:
* PREP_COLDSTART_CYCLEDEF: the cycle has cold start: one or twice per day can be any hour that has cold start initial conditions.
* PREP_WARMSTART_CYCLEDEF: the cycle has warm start: rest of the hours other than PREP_COLDSTART_CYCLEDEF based on cycle frequency; it will build model INPUT directory based on previous 6 cycles of the forecast RESTART files.
* ANALYSIS_CYCLEDEF: the cycle run GSI analysis and other data related tasks: match cycle frequency hourly or 3-hourly.
* FORECAST_CYCLEDEF: the cycle run fv3lam: the same as ANALYSIS_CYCLEDEF but does not need to be.

The length of the forecast for each hour can be control by setting:
* #FCST_LEN_HRS_CYCLES=(48 18 18 18 18 18 48 18 18 18 18 18 48 18 18 18 18 18 48 18 18 18 18 18)
* for i in {0..23}; do FCST_LEN_HRS_CYCLES[$i]=18; done
* for i in {0..23..6}; do FCST_LEN_HRS_CYCLES[$i]=48; done
Here we set cycle 0,06,12,18Z to run 48-h forecast and rest of cycles run 18-h forecast.















# real-time or retrospective




Setup real-time and retrospective 


type of experiments