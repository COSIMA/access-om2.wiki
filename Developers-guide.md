
## Building models individually

This section describes how to build each of the ACCESS-OM2 component model individually. Since this is a time consuming process it has been automated by the [`install.sh` script](Getting-started#Building-the-models)

In addition [pytest](https://docs.pytest.org) can be used to run the build tests - a successful run of these tests will result in the creation of all model executables.

On NCI you can load pytest with:
```{bash}
module use ~access/modules
module load pythonlib/pytest
```

Then run the build test:
```{bash}
python -m pytest test/test_build.py
```

If you really want to build the models individually, first follow the steps to download the model source code and change into the ACCESS-OM2 top-level directory:

```{bash}
cd /short/${PROJECT}/${USER}
git clone --recursive https://github.com/OceansAus/access-om2.git
cd access-om2
export ACCESS_OM_DIR=$(pwd)
```

Now start by compiling libaccessom2 because it is needed by the other models:

```{bash}
cd $ACCESS_OM_DIR/src/libaccessom2
./build_on_raijin.sh
```

This step invokes CMake which is used by the libaccessom2 build system. The CMake configuration file contains a reference to the OasisMCT repository and starts by downloading code from there. It also downloads a couple of other libraries such as [datetime-fortran](https://github.com/nicjhan/datetime-fortran.git) and [json-fortran](https://github.com/jacobwilliams/json-fortran.git).

Check that the YATM executable exists to determine whether the build was successful:

```
ls $ACCESS_OM_DIR/src/libaccessom2/build/bin/yatm.exe
```

Now build MOM:
```{bash}
cd $ACCESS_OM_DIR/src/mom/exp
./MOM_compile.csh --type ACCESS-OM --platform nci
```

For ice, note that the CICE build is resolution dependent.
```{bash}
cd $ACCESS_OM_DIR/src/cice5
make
```

To build the 1/4 and 1/10th degree:

```{bash}
cd $ACCESS_OM_DIR/src/cice5
make 025deg
make 01deg
```

For atmosphere:
```{bash}
cd $ACCESS_OM_DIR/src/matm
make jra55
```

## Pre-run setup and checks
You should skip this if you built the model using `install.sh`.

First check that the executables exist:

```{bash}
ls $ACCESS_OM_DIR/src/mom/exec/nci/ACCESS-OM/fms_ACCESS-OM.x
ls $ACCESS_OM_DIR/src/matm/build_jra55/matm_jra55.exe
```

and whichever of the three CICE resolutions you are using:
```{bash}
ls $ACCESS_OM_DIR/src/cice5/build_auscom_360x300_24p/cice_auscom_360x300_24p.exe
ls $ACCESS_OM_DIR/src/cice5/build_auscom_1440x1080_480p/cice_auscom_1440x1080_480p.exe
ls $ACCESS_OM_DIR/src/cice5/build_auscom_3600x2700_1200p/cice_auscom_3600x2700_1200p.exe
```

The executables then need to be copied to the directory `$ACCESS_OM_DIR/bin`.

First copy and rename mppnccombine:
```{bash}
mkdir -p $ACCESS_OM_DIR/bin
cp $ACCESS_OM_DIR/src/mom/bin/mppnccombine.nci $ACCESS_OM_DIR/bin/mppnccombine
```

Now for the model executables. As an added complication, they need to be renamed to match the `exe` names used in the experiment configuration file `config.yaml` --- check this with `grep exe $ACCESS_OM_DIR/control/*/config.yaml` (for uniqueness the name of each executable is changed to include the hash/id of the git commit from which they were built).

All three JRA-55 models need this (but **you may need to update the hash/ids**):
```{bash}
cp $ACCESS_OM_DIR/src/mom/exec/nci/ACCESS-OM/fms_ACCESS-OM.x $ACCESS_OM_DIR/bin/fms_ACCESS-OM_160db8a0.x
cp $ACCESS_OM_DIR/src/matm/build_jra55/matm_jra55.exe $ACCESS_OM_DIR/bin/matm_jra55_2318e909.exe
```
plus one of the following:

For the 1 degree JRA-55 model (but **you may need to update the hash/id**):
```{bash}
cp $ACCESS_OM_DIR/src/cice5/build_auscom_360x300_24p/cice_auscom_360x300_24p.exe $ACCESS_OM_DIR/bin/cice_auscom_360x300_24p_fe730022.exe
```

For the 1/4 degree JRA-55 model (but **you may need to update the hash/id**):
```{bash}
cp $ACCESS_OM_DIR/src/cice5/build_auscom_1440x1080_480p/cice_auscom_1440x1080_480p.exe $ACCESS_OM_DIR/bin/cice_auscom_1440x1080_480p_fe730022.exe
```

For the 1/10 degree JRA-55 model (but **you may need to update the hash/id**):
```{bash}
cp $ACCESS_OM_DIR/src/cice5/build_auscom_3600x2700_1200p/cice_auscom_3600x2700_1200p.exe $ACCESS_OM_DIR/bin/cice_auscom_3600x2700_1200p_fe730022.exe
```

For the 1 degree CORE2 model (but **you may need to update the hash/ids**):
```{bash}
cp $ACCESS_OM_DIR/src/cice5/build_auscom_360x300_24p/cice_auscom_360x300_24p.exe $ACCESS_OM_DIR/bin/cice_auscom_360x300_24p_fe730022.exe
cp $ACCESS_OM_DIR/src/mom/exec/nci/ACCESS-OM/fms_ACCESS-OM.x $ACCESS_OM_DIR/bin/fms_ACCESS-OM_160db8a0.x
cp $ACCESS_OM_DIR/src/matm/build_nt62/matm_nt62.exe $ACCESS_OM_DIR/bin/matm_nt62_b3a80f3b.exe
```

### Configure CICE build

The CICE build is grid and processor tile resolution dependent. To support our change of grid resolution (and subsequent processor resolution) the build configuration needs to be extended. Options are added to $ACCESS_OM_DIR/src/cice4/bld/build.sh and a new config if placed in $ACCESS_OM_DIR/src/cice4/ which specifies the number of PEs to use in x and y directions. 

In ACCESS-OM CICE uses a grid tiling layout called SlenderX2 (details can be found in the [CICE manual](http://csdms.colorado.edu/w/images/CICE_documentation_and_software_user's_manual.pdf) and [Performance analysis](http://www.cesm.ucar.edu/events/workshops/ws.2012/presentations/sewg/craig.pdf)). This setting tells CICE which PEs are responsible for which grid points. When configuring SlenderX2 it's important to make sure that the number of PEs in the x,y directions equally divides the resolution on that axis. So, for example, with the 1440x1080 grid we used 96x2 PEs. However the same number of PEs cannot be used for the 3600x2700 grid because 96 is not a factor of 3600.   

To further complicate matters, it makes sense for the total number of CICE PEs to be a multiple of 16 because this is the Raijin node size. Another major consideration is to give CICE sufficient compute resources so that it is not slower than MOM. For the time being we ignore performance considerations and set the CICE processor layout to 2x720. 

## Understanding the model log output

The component models of ACCESS-OM2 create a myriad of log files. This section attempts to categorise and explain these.


## Creating remapping weights

The first step in coupling models together is the generation of remapping weights files. The weights files are used by the coupler (OASIS3-MCT or [Tango](https://github.com/DoublePrecision/tango)) at runtime to transfer the coupling fields. 


### ESMFRegridWeightGen 

For the 1 and 0.25 degree ACCESS-OM configurations OASIS3-MCT/SCRIP has always been used to generate the remapping weights. This approach does not scale well. At 1 deg the generation step takes several minutes, at 0.25 deg it takes 5-6 hours. This approach is impractical for a 0.1 degree grid.

Fortunately [ESMF](https://www.earthsystemcog.org/projects/regridweightgen/) can be used instead. It supports multiprocessing and outputs weights files in a format that OASIS can use during runtime. In effect we are just replacing the SCRIP part of OASIS with ESMF. Furthermore the latest versions also support higher order interpolation schemes. 

A tool, make_remap_weights.py, is included within the ACCESS-OM2 repository that uses ESMF to create weights files.

At the time of writing it is necessary to use a development snapshot of ESMF since there is currently no release version that supports the 2nd order conservative remapping scheme. On raijin this is done with:

```
cd $ACCESS_OM_DIR/tools/contrib
./build_esmf_on_raijin.sh
```

Check that the new ESMF_RegridWeightGen executable has been built successfully:

```
ls $ACCESS_OM_DIR/tools/contrib/bin/ESMF_RegridWeightGen
```

Regenerate the weights:

```
cd ../
qsub make_remap_weights.sh
```

### Comparison of OASIS3-MCT/SCRIP and ESMF weight files

This section shows some runtime and error comparisons between OASIS-MCT/SCRIP and ESMF. They pass a field from a CORE2 grid to a MOM 1 degree grid and calculate the conservativeness and runtime of the remapping.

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

### Test status

Remapping weight creation and remapping error are tested by [ARCCSS Jenkins](https://accessdev.nci.org.au/jenkins/job/ACCESS-OM2/job/remapping/)

### Summary

This section introduced new Python tools and packages that can:
 * Generate weight files using the ESMF_RegridWeightGen tool. Using this overcomes performance limitation with OASIS3-MCT/SCRIP and makes it possible to easily build weights files for high resolution grids. 
 * Compare how well ESMF and SCRIP conserve fields passed between atmosphere and ocean grids. This shows that there is no downside to using ESMF over SCRIP.


## Testing

These models and the standard experiments are tested routinely. The test status can be seen here: https://accessdev.nci.org.au/jenkins/job/ACCESS-OM2/

## Release history

1. pre-release: 5a1f28d56ab06c12a495c21af10cb55913bdba0b
2. pre-release bugfix: 8fe4429a46de61c27b74736300cad5998cdc9836
    Containing, among others, the following changes/fixes: https://github.com/mom-ocean/MOM5/issues/175, https://github.com/mom-ocean/MOM5/issues/183, https://github.com/mom-ocean/MOM5/issues/184, https://github.com/OceansAus/access-om2/issues/13, https://github.com/OceansAus/access-om2/issues/12, https://github.com/OceansAus/access-om2/issues/11, https://github.com/mom-ocean/MOM5/issues/187
3. pre-release runoff spread: 0588afcb3df1737ae04829609c272ef1e590b807
4. pre-release salt fix: 71ee4a47b581bbd08a401dce3b063f581c584ddd
5. pre-release YATM and libaccessom2: 1b47ad6ce3f8b98047e5328a26c38229f3f083f0


