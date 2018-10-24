A simulation context identifies a simulation configuration that can be produced a certain subset of the entire simulation output.

**Warning:** to load SimFS on Piz Daint you need to:
`source /apps/pr/pr04/SimFS/simfs_daint.env`

* To create a COSMO context, you need to create a new directory and copy into it all the INPUT_* files of the simulation you want to virtualize. We will call this directory <ctx_path>.

* Run the script "/apps/pr/pr04/SimFS/examples/crClim/tools/virtualize_cosmo.sh". This script asks for the following info (all paths must be absolute): 
  - Context name: name of the context
  - Path to the context: put <ctx_path> here
  - Path to COSMO executable (including filename)
  - Paths to the input/ bc/ restarts/ output/ folders: these are just the paths to the folders, without including folders' names!
  - Path to temporary files: this is a scratch space that SimFS uses to create job script and manage conflicting files (optional, default value is $SCRATCH/tmp)
  - Path to the COSMO configuration file for SimFS. This is a LUA script containing functions to interface a COSMO simulation. The script uses a template that is instantiated with the info read from the INPUT_* files in <ctx_path>. Leave blank for using the default one.
  - COSMO Job template file: this is the template file SimFS uses to restart simulations. Leave blank for using the default one. 

* Index the files 
