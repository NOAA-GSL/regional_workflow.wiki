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


### Prepare boundary and cold start initial conditions
We need to decide how to prepare boundary and cold start initial conditions based on the availability of the external model and the needs of RRFS cycles. The boundary and initial condition should start when ever the external model forecast are available and provide enough coverage for the next several cycles in boundary length. There are no dependence between boundary and model runs. When prepare the INPUT files in the model run directory, the scripts will look back to previous 12 cycles to find the closest cycle that can provide enough boundary coverage. However, preparing the INPUT files for the cold start depends on the make_ics in the same cycle.

Here are related parameters for setting up cold start initial conditions:
* EXTRN_MDL_ICS_OFFSET_HRS="3"
* INITIAL_CYCLEDEF="00 03,15 ${CYCLEDAY} ${CYCLEMONTH} 2021 *"
* EXTRN_MDL_NAME_ICS="FV3GFS"
Those three decide we want to generate cold start initial condition for cycle hours (INITIAL_CYCLEDEF) using the forecast hour (EXTRN_MDL_ICS_OFFSET_HRS) results from the model (EXTRN_MDL_NAME_ICS), which should valid at the cycle time. In this example, the GFS 3-h forecast from 0/12Z cycle will be used to generate cold start initial condition for 03/15Z RRFS cycles.

Here are related parameters for setting up boundary conditions:
* BOUNDARY_LEN_HRS="21"
* BOUNDARY_LONG_LEN_HRS="51"
* LBC_SPEC_INTVL_HRS="1"
* EXTRN_MDL_LBCS_OFFSET_HRS="0"
* EXTRN_MDL_LBCS_SEARCH_OFFSET_HRS="0"
* EXTRN_MDL_NAME_LBCS="RAP"

The EXTRN_MDL_NAME_LBCS sets which external model will be used for boundary conditions. The interval between each boundary condition is decided by "LBC_SPEC_INTVL_HRS". It can be larger than the product available frequency from  external model forecast. We typically set it to 1 or 3. "EXTRN_MDL_LBCS_OFFSET_HRS" will look for boundary conditions from older (compare to current cycle) external model runs. We suggest to set it to 0 for data assimilation cycles. But for cold start, it can be a positive number to get faster start of the cold forecast. For example, if you set it to 3 and use RAP forecast (EXTRN_MDL_NAME_LBCS), the condition condition will come from the RAP cycle 3-hours older than the current RRFS cycle. "EXTRN_MDL_LBCS_SEARCH_OFFSET_HRS" will be used for retrospective experiment only. It trys to mimic the real-time situation and tells the current cycle to search for the boundary starting from previous "EXTRN_MDL_LBCS_SEARCH_OFFSET_HRS" hour cycle.

* BOUNDARY_LEN_HRS="21"
* BOUNDARY_LONG_LEN_HRS="51"
* BOUNDARY_CYCLEDEF="00 00-02/01,04-08/01,10-14/01,16-20/01,22,23 ${CYCLEDAY} ${CYCLEMONTH} 2021 *"
* BOUNDARY_LONG_CYCLEDEF="00 03,09,15,21 ${CYCLEDAY} ${CYCLEMONTH} 2021 *"

We can prepare two different length of the boundary conditions, based on the availability of the external model forecast.  The cycles in BOUNDARY_CYCLEDEF will generate boundary condition cover forecast length up to BOUNDARY_LEN_HRS hours. While The cycles in BOUNDARY_LONG_CYCLEDEF will generate boundary condition cover forecast length up to BOUNDARY_LONG_LEN_HRS hours.

We usually generate enough long boundary to cover several cycles that may use this boundary. Here we only give the example based on 
EXTRN_MDL_LBCS_OFFSET_HRS="0". If the external model arrives 2 hours later than the current cycle, we want to cover 12-hour forecast for the next 3 cycles, the length of such boundary condition should be 2+12+3=17 hours. It is OK to prepare a little longer boundary condition to cover mode cycles, but boundary condition process takes long time.

You don't need to set BOUNDARY_LONG_LEN_HRS and BOUNDARY_LONG_CYCLEDEF if the normal boundary can cover all the cycles.


### generate products
The product generation is based on the model forecast. For most of the case, we generate product for all the forecast files.

* FCST_LEN_HRS="18"
* POSTPROC_LEN_HRS="18"
* POSTPROC_LONG_LEN_HRS="48"
* POSTPROC_CYCLEDEF="00 00-23/01 ${CYCLEDAY} ${CYCLEMONTH} 2021 *"
* POSTPROC_LONG_CYCLEDEF="00 00,06,12,18 ${CYCLEDAY} ${CYCLEMONTH} 2021 *"

Based on the forecast length, the FCST_LEN_HRS and POSTPROC_LEN_HRS are set to the normal forecast length and POSTPROC_LONG_LEN_HRS is set to long forecast length. POSTPROC_CYCLEDEF should be the as FORECAST_CYCLEDEF and POSTPROC_LONG_CYCLEDEF set to the cycles that have longer forecast, based on setup in FCST_LEN_HRS_CYCLES. 

You don't need to set POSTPROC_LONG_LEN_HRS and POSTPROC_LONG_CYCLEDEF if all the cycles use the same forecast length.

### Time Format for CYCLEDEF  

CYCLDEFs are string and have default: "00 01 01 01 2100 *", which means to be never executed in real-time (not active) and retros (no satisfy dependence)
We only have to format to set up this string:
1) 00 HHs DDs MMs YYYYs *
      HHs can be "01-03/01" or "01,02,03" or "*"
      DDs,MMs can be "01-03" or "01,02,03" or "*"
      YYYYs can be "2020-2021" or "2020,2021" or "*"
2) start_time(YYYYMMDDHH00) end_time(YYYYMMDDHH00) interval(HH:MM:SS)
     for example: 202104010000 202104310000 12:00:00

# Setup real time runs

# Setup retrospective experiments

# Data resource for retro and how to setup new observation. 

# Archive (levels of archive) and clean (control how many cycles we need to clean) process in retro 

turn of write permission for retro data




