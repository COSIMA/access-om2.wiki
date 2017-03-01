This page documents the development of the 0.1 degree ACCESS-OM model configuration. 

## Introduction

The 0.1 degree ACCESS-OM is a new model configuration being developed by the [COSIMA](http://cosima.org.au) group. It builds on previous work, including the 0.25 degree configuration developed at [ARCCSS](http://arcccss.org.au), and the 1.0 degree from [CSIRO](http://csiro.au) and [BOM](http://bom.gov.au).

The ACCESS-OM model setup is described in detail [here](https://publications.csiro.au/rpr/pub?pid=csiro:EP125880).

This section of the wiki is intended to describe how the 0.1 degree configuration was made. This may serve as a guide for development of future configurations.

## Grids and remapping weights

The first step in coupling models together is the specification of their grids and generation of a remapping weights file. The weights file is used by the coupler (OASIS3-MCT or [Tango](https://github.com/DoublePrecision/tango)) at runtime to transfer the coupling fields. 

A collection of Python packages and tools have been developed to create the necessary grid specifications and weights files. The tools depend on Python3 and several scientific packages. [Anaconda](https://www.continuum.io/downloads) is the suggested Python distribution. Note that some of the commands on this page are computationally intensive and need a computer with more that 8Gb or RAM. 

```bash
git clone --recursive https://github.com/DoublePrecision/oasis-grids.git
cd oasis-grids
conda env create -f esmgrids/grids.yml
source activate grids
```   

On Raijin, additional dependencies are resolved with:

```bash
module load openmpi
module load netcdf
module load esmf/6.3.0rp1-intel
``` 

If tools are to be run on a machine without internet access, e.g. a Raijin compute node, then it's necessary to download the test inputs first. Otherwise it will be downloaded automatically by the tests.

```bash
cd test
wget http://s3-ap-southeast-2.amazonaws.com/dp-drop/esmgrids/test/test_data.tar.gz
cp test_data.tar.gz ../esmgrids/test/
```

The oasis-grids repository can be thought of as a toolbox for creating the files need to couple models using OASIS3-MCT.    

### Ocean, ice and atmosphere grids

This configuration uses the 0.1, 75 level MOM5 grid described [here](). The atmosphere grid is CORE2 or JRA55. This CICE horizontal grid is created based on the MOM grid, i.e. the t, u cells and the land-sea mask are the same. The [esmgrids](https://github.com/DoublePrecision/esmgrids) package (included as a submodule in the oasis-grids repository) has the ability to translate between any supported grids. 

A test has been written that demonstrates a translation between MOM and CICE grids. The test outputs a 0.1 degree CICE grid:  

```bash
cd esmgrids
python -m pytest -m cice test/test_grids.py
cd ../
``` 

The CICE grid and mask can then be found at:

```bash
esmgrids/test/test_data/output/cice_grid.nc
esmgrids/test/test_data/output/cice_mask.nc
```

### OASIS3-MCT grids

The standard OASIS3-MCT configuration involves creating grids.nc, masks.nc and areas.nc files. These files contain the specifications for all grids in the OASIS format. OASIS will use these files and its namcouple configuration file to create the remapping weights. For this it uses the [SCRIP](http://oceans11.lanl.gov/trac/SCRIP) library. The remapping weights are automatically created if they don't exist when OASIS starts.

The oasis-grids repository contains a tool ```oasisgrids.py``` that can be used to make the above files using model grid definitions. The easiest way to see how this tool works is to look at the tests. The following test makes the OASIS configs for our 0.1 degree configuration. Tests also exist for a one degree configuration. 

```bash
python -m pytest -m accessom_tenth test/test_grids.py
```

The resulting files are at:

```bash
test/test_data/output/grids.nc
test/test_data/output/masks.nc
test/test_data/output/areas.nc
```

We expect that these files won't be used for ACCESS-OM 0.1 deg because SCRIP is slow and can't be parallelised. However they are needed to test the hunch and to compare with the alternative, ESMF.  

### ESMF remapping weights files 

As mentioned above OASIS3-MCT/SCRIP has limitations when creating remapping weights files. The main limitation is that it is very slow for large grids. It can take hours to make the weights for a 0.25 degree grid, working with a 0.1 degree grid is likely impractical. 

Fortunately [ESMF](https://www.earthsystemcog.org/projects/regridweightgen/) can be used instead. It supports multiprocessing and outputs weights files in a format that OASIS can use during runtime. In effect we are just replacing the SCRIP part of OASIS with ESMF.

A tool, remapweights.py, is included within oasis-grids that uses ESMF to create weights files. A test has been written to this for the 0.1 degree model:

```bash
python -m test -s -m accessom test/test_remap.py
```

See the output in:

```bash
test/test_data/output/{SRC}_{DEST}_conserve.nc
```

In order to run this an installations of MPI is recommended and ESMF_RegridWeightGen is needed. On raijin this is satisfied with the modules loaded earlier. Alternatively, on Ubuntu or Debian system, ESMF_RegridWeightGen can be built using a script provided in the oasis-grids repository:

```
cd contrib
./build_esmf.sh
```

### Comparison of OASIS3-MCT/SCRIP and ESMF weight files

Test cases have been developed to compare OASIS-MCT/SCRIP with ESMF. They pass a field from a CORE2 grid to a MOM 1 degree grid and calculate the conservativeness and runtime of the remapping. They can be run with:

```bash
python -m pytest -s -m conservation test/test_oasis.py
python -m pyrest -s -m conservation test/test_remap.py
```  

The tests on the 1 degree grid show that EMSF is more conservative than OASIS3-MCT/SCRIP:

| Remapper | Relative Error | Runtime (s) |
|----------|----------------|-------------|
| OASIS-MCT/SCRIP | 9.5e-10 |  118.5      |
| ESMF            | 3.4e-16 |  23.2       |

From the CORE2 to a MOM 0.1 degree grid:

| Remapper | Relative Error | Runtime (s) |
|----------|----------------|-------------|
| OASIS-MCT/SCRIP | -       |  -          |
| ESMF            | 1.6e-14 |  169.7      |


There are no numbers for OASIS on the 0.1 degree grid, this did not complete after several hours. 

The runtimes give the time it takes to build the weights file and remap a single field. They are rough and unoptimised, for example, the OASIS remapping is done in Fortran, while the ESMF one uses Python. 

The OASIS3-MCT/SCRIP error looks high. It might be worth further investigation if this remapping approach is to be used. For the 0.1 degree configuration we are restricted to ESMF in any case for performance reasons.   

### Summary

This section introduced new Python tools and packages that can:
 * Create a programmatic representation of Earth System Model grids and translate between grids. We used this to translate a MOM grid to a format understood by the CICE model.
 * Generate the OASIS3-MCT grid specification files grids.nc, masks.nc, areas.nc from the model grids that are to be coupled. 
 * Generate weight files using the ESMF_RegridWeightGen tool. Using this overcomes performance limitation with OASIS3-MCT/SCRIP and makes it possible to easily build weights files for high resolution grids. 
 * Compare how well ESMF and SCRIP conserve fields passed between atmosphere and ocean grids. This shows that there is no downside to using ESMF over SCRIP.

For further information and the testing status of the tools see the Github pages at [oasis-grids](https://github.com/DoublePrecision/oasis-grids) and [esmgrids](https://github.com/DoublePrecision/esmgrids). 

### Problems?

If there are any problems or questions about running the above commands:

1. Please take a look at the .travis.yml file in the oasis-grids repository. This contains the list of commands needed to run all tests on the cloud. They run on a recent Ubuntu machine. The status of tests can be found on [Travis](https://travis-ci.org/DoublePrecision/oasis-grids)
2. Lodge an issue on [GitHub](https://github.com/DoublePrecision/oasis-grids/issues)
3. Contact nic@doubleprecision.com.au

## Basic Model Timestepping

This section describes the steps taken to get the model to timestep. The goal is to get it ticking over, producing checksums and completing a single day run. The checksums can then be used to ensure there are no regressions when code changes are made later in the development.  

### Set up a ACCESS-OM experiment
The new workspace is based on the [ACCESS-OM run instructions](https://github.com/OceansAus/access-om). Hereafter the environment variable $ACCESS_OM_DIR refers to the top-level directory of the access-om repository checkout.
 
### Configure CICE build 
The CICE build is grid and processor tile resolution dependent. To support our change of grid resolution (and subsequent processor resolution) the build configuration needs to be extended. Options are added to $ACCESS_OM_DIR/src/cice4/bld/build.sh and a new config if placed in $ACCESS_OM_DIR/src/cice4/ which specifies the number of PEs to use in x and y directions. 

In ACCESS-OM CICE uses a grid tiling layout called SlenderX2 (details can be found in the [CICE manual](http://csdms.colorado.edu/w/images/CICE_documentation_and_software_user's_manual.pdf) and [Performance analysis](http://www.cesm.ucar.edu/events/workshops/ws.2012/presentations/sewg/craig.pdf). This setting tells CICE which PEs are responsible for which grid points. When setting the number of PEs it's important to make sure that the number of PEs in the x,y directions equally divides the resolution on that axis. So, for example, with the 1440x1080 grid we used 96x2 PEs. However the same number of PEs cannot be used for the 3600x2700 grid because 96 is not a factor of 3600.   

To further complicate matters, it makes sense for the total number of CICE PEs to be a multiple of 16 because this is the size of the Raijin nodes. Another major consideration is to give CICE sufficient compute resources so that it is not slower than MOM. For the time being we ignore performance considerations and set the CICE processor layout to 2x144. 

### Compile all models
Instructions for this are [here](https://github.com/OceansAus/access-om). Note the special compile step for CICE at 0.1 degree resolution.

### Create new model input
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

### Setup MOM configuration (input.nml)

Broadly speaking the approach here is leave all ocean physics related options to be the same as for the MOM+SIS 0.1 degree config, remove all MOM+SIS coupling and SIS (ice) options, and add all ACCESS-OM coupling and time management options from the 0.25 degree ACCESS-OM MOM input.nml.

### Setup CICE configuration (cice_in.nml)

Update the number of PEs used:
```
&domain_nml
    nprocs = 288
```

### Setup OASIS configuration (namcouple)

Various lines need to be changed in the OASIS namcouple file:
    - Make sure the names of the remapping weights files are correct. These are the lines beginning with `rmp_`. 
    - Update MOM and CICE resolutions. These are lines with numbers like `1440 1080` or `192 94`.
    - Enable debug output:
```
$NLOGPRT
2
$END
```

### Setup the runtime for a single day

### Run the model!

```{bash}
cd $ACCESS_OM_DIR/01_deg
mpirun -np 2698 $ACCESS_OM_DIR/src/mom/exec/nci/ACCESS-OM/fms_ACCESS-OM.x : -np 244 $ACCESS_OM_DIR/src/cice4/build_access-om_3600x2700_192p/cice_access-om_3600x2700_192p.exe : -np 1 $ACCESS_OM_DIR/src/matm/build_nt62/matm_nt62.exe |& mom.out
```

### Check output 

A successful 1 day run.

A description of all the output files from the models and what they contain.

## Programming interfaces

This section describes updates, fixes and optimisations made to the model coupling interfaces. 

Todo:
- Address GitHub issues
- Code review