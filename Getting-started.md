
This page will help you to get to the point of running some basic test cases using ACCESS-OM2. It is divided into several sections:

  1. [Quick start for Raijin users](#quick-start)
  1. [Downloading source code](#downloading-source-code)
  1. [Building the models](#building-the-models)
  1. [Running a test case](#running-a-test-case)
  1. [Checking model output](#checking-model-output)

## Quick start

If you are using the [Raijin](http://nci.org.au/systems-services/peak-system/raijin/) supercomputer at [NCI](http://nci.org.au/) then you can use pre-built executables and the standard inputs.

The following steps will run the 1 degree JRA55 RYF experiment.

First download the experiment configuration:
```{bash}
cd /short/${PROJECT}/${USER}/
mkdir -p access-om2/control
cd access-om2/control
git clone https://github.com/OceansAus/1deg_jra55_ryf.git
cd 1deg_jra55_ryf
```

Edit the `shortpath` line in the `config.yaml` to reflect your ${PROJECT}. Then:

```{bash}
module load payu
payu run
```

This uses the [payu](https://github.com/marshallward/payu) workflow management tool to prepare the run and submit it as a job to the PBS job queue. See the [Raijin User Guide](https://opus.nci.org.au/display/Help/Raijin+User+Guide) to learn about job management.

You can now skip to the end of this page: [Checking model output](#checking-and-examining-your-results).

### Standard test cases

In addition to the 1 degree JRA55 RYF experiment used above, there are a number of other standard experiments which can be run by following the [Quick start](#quick-start) instructions. To run these replace:

```
git clone https://github.com/OceansAus/1deg_jra55_ryf.git
cd 1deg_jra55_ryf
```

With any of the following repositories:

* https://github.com/OceansAus/1deg_jra55_iaf.git
* https://github.com/OceansAus/1deg_core_nyf.git
* https://github.com/OceansAus/025deg_jra55_ryf.git
* https://github.com/OceansAus/025deg_jra55_iaf.git
* https://github.com/OceansAus/01deg_jra55_ryf.git
* https://github.com/OceansAus/01deg_jra55_iaf.git

## Downloading ACCESS-OM2 and understanding repository layout

As the previous section showed, on Raijin only the experiment configuration needs to be downloaded to use ACCESS-OM2. This is because, by default, the configurations reference pre-existing executables and inputs. However, if you wish to dig into the details of the model, modify input or code, or set it up on a different machine, then it is necessary to download and familiarise yourself with the entire ACCESS-OM2 repository.

### Downloading the ACCESS-OM2 repository

First, to download the entire ACCESS-OM2 repository, including all of the configurations and source code:

```{bash}
cd /short/${PROJECT}/${USER}
git clone --recursive https://github.com/OceansAus/access-om2.git
```

Then, to simplify future instructions we give this directory a short name with:

```{bash}
cd access-om2
export ACCESS_OM2_DIR=$(pwd)
```

If you already have an existing download and would like to update to the latest version see the tutorial on [updating an experiment](Tutorials#updating-an-experiment).

### The repository layout

The project is arranged into a collection of repositories that are linked together using git [[submodules|http://git-scm.com/docs/git-submodule]]. The access-om2 repository is the parent, with other repositories embedded within it.

```{bash}
cd $ACCESS_OM2_DIR
tree -L 2 -d
.
├── control
│   ├── 01deg_jra55_iaf
│   ├── 01deg_jra55_ryf
│   ├── 025deg_jra55_iaf
│   ├── 025deg_jra55_ryf
│   ├── 1deg_core_nyf
│   ├── 1deg_jra55_iaf
│   └── 1deg_jra55_ryf
├── src
│   ├── cice5
│   ├── libaccessom2
│   └── mom
├── test
│   └── checksums
└── tools
    ├── contrib
        └── esmgrids
```

When you clone access-om2, the matching versions of MOM5, CICE and libaccessom2 are known by git and can be downloaded also.

## Building the models

The easiest is simply
```{bash}
cd $ACCESS_OM2_DIR
./install.sh
```

which should will build executables for all models at all resolutions. The executables will be placed in the `$ACCESS_OM2_DIR/bin/` directory.

## Running a test case

Each of the model configurations is run by [payu](https://github.com/marshallward/payu) from within its respective directory in `$ACCESS_OM2_DIR/control/`. The `config.yaml` within each of these subdirectories gives the PBS specification for the job, including executable names.

You will need to edit `config.yaml` to set the `project:` and `shortpath:` settings appropriately.  If you have built your own executabls or wish to use your own input then it will also be necessary to modify the `exe:` and `input:` settings.

For example, to run the 1 degree JRA-55 RYF experiment:
```{bash}
export EXP_DIR=$ACCESS_OM2_DIR/control/1deg_jra55_ryf/
cd $EXP_DIR
module load payu
payu run
```

or to do N runs:
```{bash}
payu run -n N
```

On NCI, status of submitted runs can be checked with `qstat -u ${USER}`.

## Checking model output

If the run is successful output is stored in `$EXP_DIR/archive`. The [payu documentation](http://payu.readthedocs.io/en/latest/design.html) provides and explanation of where run output is stored.

If the run is unsuccessful you can find output in `$EXP_DIR/access-om2.err` and any output from the run will be in `$EXP_DIR/work`.

