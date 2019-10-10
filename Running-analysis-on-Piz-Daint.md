
## 1) Source the script to set the environment up:
```
source /apps/pr/pr04/SimFS/simfs_daint.env 
```
Make sure the ```simfs``` command is available. 

## 2) Start the DV server
```
simfs <ctx_name> start
```

## 3) Run the analysis application as:
```
simfs <ctx_name> run srun <analysis command and args>
```

### Profiling
Alternatively, the analysis can be profiled by running it with the ```profile_run``` command:
```
simfs <ctx_name> profile_run srun <analysis command and args>
```
In this case, the analysis will be profiled using LibLSB (https://github.com/spcl/liblsb, already available with the SimFS installation on Piz Daint). The profiling data will be created in a file named "lsb.profile.r0", which reports:
 - the operation name (e.g., ```dvl_nc_open```, ```dvl_nc_close```)
 - the operation count: how many operation of this type have been executed until that point
 - the operation ID: just a numerical ID that identifies the operation
 - the time from the start of the analysis (in microseconds)
 - the profiling overhead. 
A profiling file example is reported here:
```
➜  precip_tracking_3mP cat lsb.profile.r0
# Sysname : Linux
# Nodename: salvo-tp
# Release : 5.0.0-29-generic
# Version : #31~18.04.1-Ubuntu SMP Thu Sep 12 18:29:21 UTC 2019
# Machine : x86_64
# Execution time and date (UTC): Thu Oct 10 08:30:24 2019
# Execution time and date (local): Thu Oct 10 10:30:24 2019
# Reported time measurements are in microseconds
# pretty output format
      op_name     op_count        op_id       id         time     overhead 
  dvl_nc_open             0             0          0 7455.064976            0 
  dvl_nc_open             0             0          1 161990.636941            0 
 dvl_nc_close             0             4          0 175824.353921            0 
 dvl_nc_close             0             4          1 175981.968844            0 
  dvl_nc_open             1             0          0 1737981.322333            1 
  dvl_nc_open             1             0          1 1879151.249720            0 
 dvl_nc_close             1             4          0 1891595.426036            0 
 dvl_nc_close             1             4          1 1891669.816765            0 
  dvl_nc_open             2             0          0 4356867.166327            0 
  dvl_nc_open             2             0          1 10649987.550816            0 
 dvl_nc_close             2             4          0 10662485.854737            0 
 dvl_nc_close             2             4          1 10662573.341084            0 
  dvl_nc_open             3             0          0 10896696.162718            0 
  dvl_nc_open             3             0          1 20921355.134810            0 
 dvl_nc_close             3             4          0 20936228.944207            0 
 dvl_nc_close             3             4          1 20936318.677306            0 
...
# Runtime: 119.310062 s (overhead: 0.000006 %) 121 records

```

The operation ID delimits the beginning and the ending of the operation (0: begin; 1: end). The operation count is just the incremental count of the operation seen by DVLib. The operation ID is the numerical ID of the operation. The reported time (in microseconds) is the time at which the event has been seen (relative to the analysis starting time). 

The profiling results can be visualized with the script that is in `utils/plot_profile_info.R`:
```
Rscript --vanilla ./plot_profile_info.R <profiling output file> <output pdf path>
```

**Note:** R is required to run this script (```apt-get install r-base```)

Here is an example of the generated plot:
![](https://github.com/spcl/SimFS/blob/master/utils/profile_plot.png)

## Notes

* in the current settings, the analysis job may be delayed of zero, one, or more simulation jobs times. So please set the walltime of the analysis job so to account for that. This is bad, but we are looking for solutions to it. ;) 

* batch jobs seem to not run from /app/. Still, would be nice to keep the anlysis applications there. To do so, you need to create/copy the job in $HOME or $SCRATCH and make sure the job script runs the applications in /app/

