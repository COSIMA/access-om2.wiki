## Quick start for NCI Raijin users

The following 8 steps will run the 0.25 degree JRA55 RYF experiment.

```{bash}
cd /short/${PROJECT}/${USER}/
mkdir -p access-om2/control
cd access-om2/control
git clone https://github.com/OceansAus/025deg_jra55_ryf.git
cd 025deg_jra55_ryf
```

Edit the `shortpath` line in the `config.yaml` to reflect your ${PROJECT}. Then:

```{bash}
module load payu/dev
payu run
```

It may be necessary to add the `module load payu/dev' to your .bashrc
