This page documents the development of the 0.1 degree ACCESS-OM model configuration. 

## Introduction

The 0.1 degree ACCESS-OM is a new model configuration being developed by the [COSIMA](cosima.org.au) group. It builds on previous work, including the 0.25 degree configuration developed at [ARCCSS](arcccss.org.au), and the 1.0 degree from [CSIRO](Cairo.au) and [BOM](bom.gov.au).

The ACCESS-OM model setup is described in detail [here]().

This section of the wiki is intended to describe how the 0.1 degree configuration was made. This may serve as a guide for development of future configurations.

## Grid, mask and remapping weights creation

The first step in coupling models together is the specification of their grids and generation of a remapping weights file. The weights file is used by the coupler (OASIS3-MCT or [Tango](https://github.com/DoublePrecision/tango)) at runtime to transfer the coupling fields. 

A collection of Python packages and tools have been developed to create the necessary grid specifications and weights files. The tools depend on Python3 and several scientific packages. [Anaconda](https://www.continuum.io/downloads) is the suggested Python distribution. Note that some of the commands on this page are computationally intensive and need a computer with more that 8Gb or RAM. 

```bash
git clone --recursive https://github.com/DoublePrecision/oasis-grids.git
cd oasis-grids
conda env create -f esmgrids/grids.yml
source activate grids
```   
    
### Ocean, ice and atmosphere grids

This configuration uses the 0.1, 75 level MOM5 grid described [here](). It also use the CORE2 or JRA55 grids in the atmosphere. No 0.1 degree CICE horizontal grid exists and needs to be created. This grid is created based on the MOM grid, i.e. the t, u cells and the land-sea mask are the same. The [esmgrids](https://github.com/DoublePrecision/esmgrids) package which is included in the oasis-grids repository has the ability to translate between any supported grids. 

A test has been written that demonstrates a translation between MOM and CICE grids. The test outputs a 0.1 degree CICE grid:  

```bash
cd esmgrids
python -m pytest -m cice test/test_grids.py
``` 

The CICE grid and mask can then be found at:

```bash
oasis-grids/esmgrids/test/test_data/output/cice_grid.nc
oasis-grids/esmgrids/test/test_data/output/cice_mask.nc
```

### OASIS3-MCT grids

This step should be skipped when coupling high resolution models. See the discussion below on ESMF for the preferred approach.

The standard OASIS3-MCT configuration involves creating grids.nc, masks.nc and areas.nc files. These files contain the specifications for all grids being coupled in the OASIS format. OASIS will use these files and its namcouple configuration file to create the remapping weights files. For this it uses the [SCRIP](http://oceans11.lanl.gov/trac/SCRIP) library. The remapping weights are automatically created if they don't exist when OASIS starts.

The oasis-grids repository contains a tool ```oasisgrids.py``` that can be used to make the above files using original model grid definitions. The easiest way to see how this tool works is to look at the tests. The following test makes the grids.nc, masks.nc and areas.nc needed to couple JRA55 with MOM and CICE at 0.1 degree. Tests also exist for a one degree configuration. 

```
```

### Remapping weights files 

Using OASIS3-MCT/SCRIP to create remapping weights files  

### Comparison of OASIS3-MCT/SCRIP and ESMF weight files

## Model Programming interfaces

## Credits