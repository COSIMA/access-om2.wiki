This page documents the development of the 0.1 degree ACCESS-OM model configuration. 

## Introduction

The 0.1 degree ACCESS-OM is a new model configuration being developed by the [COSIMA](cosima.org.au) group. It builds on previous work, including the 0.25 degree configuration developed at [ARCCSS](arcccss.org.au), and the 1.0 degree from [CSIRO](Cairo.au) and [BOM](bom.gov.au).

The ACCESS-OM model setup is described in detail [here]().

This section of the wiki is intended to describe how the 0.1 degree configuration was made. This may serve as a guide for development of future configurations.

## Grid, mask and remapping weights creation

The first step in coupling models together is the specification of their grids and generation of a remapping weights file. The weights file is used by the coupler (OASIS3-MCT or [Tango](https://github.com/DoublePrecision/tango)) at runtime to transfer the coupling fields. 

A collection of Python packages and tools have been developed to create the necessary grid specifications and weights files. The tools depend on Python3 and several scientific packages. [Anaconda](https://www.continuum.io/downloads) is the suggested Python distribution. 

```bash
git clone --recursive https://github.com/DoublePrecision/oasis-grids.git
cd oasis-grids

```   
    
### Ocean, ice and atmosphere grids

This configuration uses the 0.1, 75 level MOM5 grid described (here)[]. It also use the CORE2 or JRA55 grids in the atmosphere. No 0.1 degree CICE horizontal grid exists and needs to be created. This grid is created based on the MOM grid, i.e. the t, u cells and the land-sea mask are the same. The [esmgrids](https://github.com/DoublePrecision/esmgrids) package which is included in the oasis-grids repository has the ability to translate between any supported grids. 

A test has been written that demonstrates a translation between MOM and CICE grids. The test outputs a 0.1 degree CICE grid:  

```bash
python -m pytest -m test/test_grids.py
``` 

The CICE grid can then be found in:

```bash
```

### OASIS3-MCT grids

It's recommended that this step be skipped when coupling high resolution models. See the discussion below on ESMF for the preferred approach.

### Remapping weights files

### Comparison of OASIS3-MCT/SCRIP and ESMF weight files

## Model Programming interfaces

## Credits