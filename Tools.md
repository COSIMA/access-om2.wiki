
## Creating OASIS coupling fields restarts

This section describes how to create the initial coupling field restarts. 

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



