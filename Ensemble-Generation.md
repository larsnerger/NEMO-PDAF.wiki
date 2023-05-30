In the NEMO-PDAF code one can either use model snapshots or a covariance matrix file to initialize the ensemble. The use of the covairance matrix is described in general on the PDAF website at https://pdaf.awi.de/trac/wiki/EnsembleGeneration.

Using a covariance matrix has the advantage that the major uncertainties are already represented in a relatively small ensemble.

## Generating the covariance matrix file 

The code for generating a covariance matrix is located in `TOOLS/generate_covar/`. 

The implementation follows the usual offline mode of PDAF, but here PDAF itself is not initialized. Several of the routines used in the program are identical to the online inplementation of PDAF with NEMO. The difference to the online code is that here the grid infromation cannot be obtained from NEMO modules but needs to be read from a file. Thus the use-includes from NEMO are deactivated and the variables are defined in the code itself. When running the program, the model grid infromation is read from a NEMO output file. This is then used for the state vector, which is defined analogous to the online assimilation code.

The program only works with a single MPI process, because the singular value decomposition computed inside the code is not parallelized.  

### Compiling

The compilation directly uses the compile definitions of PDAF. For this, one seed to set `BASEDIR` in the `Makefile` to the root directory of the PDAF installation. When this is done one can directly compile executing `make`.

### Configuration and running

The program needs the namelist file `pdaf.nml` present in the directory as well as `namelist_cfg.pdaf` from the assimilation code. 

Here `pdaf.nml` includes the specification for the file used to read the model grid information. In addition one specifies the type of the snapshot reading (single file with namy snapshots or many files with one snapshot each), how many model snapshots are used and the window size of the running mean in case that a running mean is subtracted. In addition one has to specify the directory from which the snapshots are read.

The information read from `namelist_cfg.nml` is the namelist `tasks_nml`. Here the value of `tasks` is not used by the program, because it always only uses a single task since there is no model present in the program. To read model snapshots one has to specify the input files. This is already done in the example namelist files in examples/ORCA2_PISCES.

Having configured the namelists one can run the program. This can be done interactively, e.g. on a workstation or in a batch job. 

The program writes a NetCDF file holding the singular values (EOFs) and singular values. The EOFs are stored like model fields. Thus they can easily be plotted to visualize the spatially varying patterns of the EOFs.

**Note**: Dependent on the model setup the memory required by the program can be rather high. E.g. for the rather coarse example of ORCA2_PISCES using dim_ens=60 and the 5 fields from the NEMO physics and a runnign mean, the routine for the covariance generation allocates about 3.2 GB of memory.

## Using the covariance matrix 

To use the coariance matrix to initialize the ensemble for data assimilation, one has to specify the file `file_covar` in `namelist_cfg.pdaf` and one has to set `type_ens_init = 3`. In this case, the ensemble is directly sampled from the coviarance matrix information. 

