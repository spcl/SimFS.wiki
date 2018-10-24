
* Source the script to set the environment up:
```
source /apps/pr/pr04/SimFS/simfs_daint.env 
```
Make sure the simfs command is available. 

* Run the analysis application as:
```
simfs <ctx_name> run srun <analysis command and args>
```

* Note: in the current settings, the analysis job may be delayed of zero, one, or more simulation jobs times. So please set the walltime of the analysis job so to account for that. This is bad, but we are looking for solutions to it. ;) 

* **Note** batch jobs seem to not run from /app/. Still, would be nice to keep the anlysis applications there. To do so, you need to create/copy the job in $HOME or $SCRATCH and make sure the job script runs the applications in /app/

