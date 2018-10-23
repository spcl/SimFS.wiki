A simulation context identifies a simulation configuration that can be produced a certain subset of the entire simulation output.

**Warning:** to load SimFS on Piz Daint you need to:
`source /apps/pr/pr04/SimFS/simfs_daint.env`

1. To create a COSMO context, you need to create a new directory and copy into it all the INPUT_* files of the simulation you want to virtualize.

2. Run the script "/apps/pr/pr04/SimFS/examples/crClim/tools/virtualize_cosmo.sh". This script asks for.
  * Context name: this identifies the context and has to be unique. It is used to run the DV or the analysis on a specific context.
  * Path to the SimFS context: you need to c 