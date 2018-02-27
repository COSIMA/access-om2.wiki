For a new install:
```{bash}
cd /short/${PROJECT}/${USER}
git clone --recursive https://github.com/OceansAus/access-om2.git
cd access-om2
./install.sh
```

or if you have an existing download and would like to update to the latest version:
**WARNING:** `git submodule update` will overwrite existing configurations in `control` - see [issue 42](https://github.com/OceansAus/access-om2/issues/42#issuecomment-346602379)

```{bash}
cd /short/${PROJECT}/${USER}
cd access-om2
git pull
git submodule update
```

Now set environment variables. This depends on the shell you're using (type `echo $0` to check; if neither bash nor tcsh, switch to bash with `exec /bin/bash`):

In bash:
```{bash}
export ACCESS_OM_DIR=$(pwd)
```
or in tcsh:
```{tcsh}
setenv ACCESS_OM_DIR `pwd`
```

The next step is to create the payu 'laboratory' by downloading experiment input data and creating directories.

```{bash}
./get_input_data.py
```

If the above script does not work for any reason the input can be setup manually with: **TODO: UPDATE HASH!**
```{bash}
cp /short/public/access-om2/input_b8053e87.tar.gz ./
tar zxvf input_b8053e87.tar.gz
```

## Compile

Now to build each model. There are several ways to do this. 

### The easy way
The easiest is simply
```{bash}
./install.sh
```
which should build and install model configurations at 1, 1/4 and 1/10th degree resolution with JA55 forcing and also at 1 degree resolution with CORE forcing. You can then skip to the "Run" section below.

### With pytest (currently not working)
Alternatively, if you have [pytest](https://docs.pytest.org) available, it can compile all models, at 1, 1/4 and 1/10th degree resolution. This is the easiest option if available.

On NCI you can load pytest with: 
```{bash}
module use ~access/modules
module load pythonlib/pytest
```

Then do compilation (might take 10-15 min):
```{bash}
python -m pytest test/test_build.py
```
You can then skip to the "Pre-run setup and checks" section below.

### The hard way
Otherwise, the models can be build individually. Start with OASIS because it is needed by the others:

```
export ACCESS_OM_DIR=$(pwd)
export OASIS_ROOT=$ACCESS_OM_DIR/src/oasis3-mct/
cd $OASIS_ROOT
make
```

Now compile the ocean, ice and file-based atmosphere.

For ocean:
```{bash}
cd $ACCESS_OM_DIR/src/mom/exp
./MOM_compile.csh --type ACCESS-OM --platform nci
```

For ice, note that the CICE build is resolution dependent.
To build the 1 degree model do:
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

For atmosphere with JRA-55 forcing:
```{bash}
cd $ACCESS_OM_DIR/src/matm
make jra55
```
or CORE forcing:
```{bash}
cd ${ACCESS_OM_DIR}/src/matm
make core
```

## Pre-run setup and checks:
You should skip this if you built the model using `install.sh`.

First check that the executables exist:

MOM:
```{bash}
ls $ACCESS_OM_DIR/src/mom/exec/nci/ACCESS-OM/fms_ACCESS-OM.x
```

JRA atmosphere
```{bash}
ls $ACCESS_OM_DIR/src/matm/build_jra55/matm_jra55.exe
```
or CORE atmosphere
```{bash}
ls $ACCESS_OM_DIR/src/matm/build_nt62/matm_nt62.exe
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

Now for the model executables. In order to track versions, MOM, CICE and MATM executables are renamed to include the git hash of the commit from which they were built, and these renamed executables need to be specified as `exe:` in the relevant `config.yaml`. If you built the easy way, `install.sh` runs `hashexe.sh` to do all this automatically. However `hashexe.sh` assumes that executables have been built for all CICE resolutions and also with CORE forcing at 1 deg. If you've only built one version you'll need to have a look at `hashexe.sh` to see how to rename your executables and edit `config.yaml`.