This section describes the steps taken to get the model to timestep. The goal is to get it ticking over, producing checksums and completing a single day run. The checksums can then be used to ensure there are no regressions when code changes are made later in the development.  

## Set up a ACCESS-OM experiment
The new workspace is based on the [ACCESS-OM run instructions](https://github.com/OceansAus/access-om). Hereafter the environment variable $ACCESS_OM_DIR refers to the top-level directory of the access-om repository checkout.
 
## Configure CICE build 
The CICE build is grid and processor tile resolution dependent. To support our change of grid resolution (and subsequent processor resolution) the build configuration needs to be extended. Options are added to $ACCESS_OM_DIR/src/cice4/bld/build.sh and a new config if placed in $ACCESS_OM_DIR/src/cice4/ which specifies the number of PEs to use in x and y directions. 

In ACCESS-OM CICE uses a grid tiling layout called SlenderX2 (details can be found in the [CICE manual](http://csdms.colorado.edu/w/images/CICE_documentation_and_software_user's_manual.pdf) and [Performance analysis](http://www.cesm.ucar.edu/events/workshops/ws.2012/presentations/sewg/craig.pdf). This setting tells CICE which PEs are responsible for which grid points. When setting the number of PEs it's important to make sure that the number of PEs in the x,y directions equally divides the resolution on that axis. So, for example, with the 1440x1080 grid we used 96x2 PEs. However the same number of PEs cannot be used for the 3600x2700 grid because 96 is not a factor of 3600.   

To further complicate matters, it makes sense for the total number of CICE PEs to be a multiple of 16 because this is the size of the Raijin nodes. Another major consideration is to give CICE sufficient compute resources so that it is not slower than MOM. For the time being we ignore performance considerations and set the CICE processor layout to 2x144. 

## Compile all models
Instructions for this are [here](https://github.com/OceansAus/access-om). Note the special compile step for CICE at 0.1 degree resolution.

## Create new model input
Input for all models needs to be collected together and placed in $ACCESS_OM_DIR/input/01deg. 
  - The MOM inputs are taken from [this MOM+SIS configuration](https://github.com/aidanheerdegen/mom01v5_kds75.git). 
  - The MATM inputs can be copied from the 1 or 0.25 degree ACCESS-OM configuration, e.g at $ACCESS_OM_DIR/input/025deg. 
  - The CICE inputs output by the tests run in the previous section:
```bash
python -m test -m accessom test/test_remap.py
cd esmgrids
python -m pytest -m cice test/test_grids.py
cd ../
```
  - The OASIS weights and restarts are also created with the command from above:
```bash
python -m test -m accessom test/test_remap.py
```

## Setup MOM configuration (input.nml)

Broadly speaking the approach here is leave all ocean physics related options to be the same as for the MOM+SIS 0.1 degree config, remove all MOM+SIS coupling and SIS (ice) options, and add all ACCESS-OM coupling and time management options from the 0.25 degree ACCESS-OM MOM input.nml.

## Setup CICE configuration (cice_in.nml)

Update the number of PEs used:
```
&domain_nml
    nprocs = 288
```

Change the timestep

## Setup OASIS configuration (namcouple)

Various lines need to be changed in the OASIS namcouple file:
  - Make sure the names of the remapping weights files are correct. These are the lines beginning with `rmp_`. 
  - Update MOM and CICE resolutions. These are lines with numbers like `1440 1080` or `192 94`.
  - Update the coupling timestep between ocean and ice.
  - Update the lag between ice and atmosphere.
  - Enable various kinds of debug output:

```
$NLOGPRT
2
$END
```

## Setup the runtime and timestep of all models

## Other changes/fixes

- Don't dump coupling fields, MOM crashes in the mpp_global ops.
- Remove conservative field smoothing. (Aidan has fixed this in mainline). 

## Run the model!

```{bash}
cd $ACCESS_OM_DIR/01_deg
mpirun -np 2698 $ACCESS_OM_DIR/src/mom/exec/nci/ACCESS-OM/fms_ACCESS-OM.x \
: -np 244 $ACCESS_OM_DIR/src/cice4/build_access-om_3600x2700_288p/cice_access-om_3600x2700_288p.exe \
: -np 1 $ACCESS_OM_DIR/src/matm/build_nt62/matm_nt62.exe |& tee mom.out
```

## Check output 

A successful 1 day run.

A description of all the output files from the models and what they contain.