## Archiving model output

Check that the line
```
# postscript: sync_output_to_gdata.sh
```
is commented out in `$ACCESS_OM_DIR/control/1deg_jra55_ryf/config.yaml`, or if not, that `GDATADIR` in `sync_output_to_gdata.sh` that is in fact where you want output and restarts to be written.
**WARNING: double-check `GDATADIR` so you don't overwrite existing output!** - see below.

## Updating an experiment

**CAUTION: OUT OF DATE!** SEE [ISSUE 42](https://github.com/OceansAus/access-om2/issues/42#issuecomment-346602379)

### Use a git branch for each experiment 

Each experiment can be assigned a separate git branch via
```
git branch expt
git checkout expt
```
where `expt` is the name for your experiment. For clarity it's best if this matches the name of the output directory used for the COSIMA Cookbook (e.g. `1deg_jra55_ryf_spinupN` in the next section).
For that matter you could also put the experiment name as the first line of `$ACCESS_OM_DIR/control/1deg_jra55_ryf/ocean/diag_table` which will make it appear in the MOM output netcdf file metadata as the global title field.

More details [here](https://github.com/OceansAus/access-om2/wiki/Contributing-to-model-configurations). 
## Starting an experiment using existing restarts

aidan [09:28 AM]
Care to share in case anyone else has the same problem?

nic [10:35 AM]
yes, sorry.
The problem was/is that CICE figures out its restart date based on an offset kept in the netcdf header of the restart file. This offset is from the beginning of the experiment and counted in seconds.
the other models just use a restart date.
the problem was that my experiment start date was different from Andrew, hence the ice restart date calculation came up with something different.
so when I said that I dont see any difference between our configs I wasn't looking very hard.

aidan [10:40 AM]
You had to edit the cice restart file to make this work?

nic [10:41 AM]
no, I had to edit the accessom2.nml to make the forcing_start_date the same as his.
this setup is not very clear/intuitive

however fixing cice date handling might be biting of more than we want to chew

aidan [10:51 AM]
I'm thinking this might be a pretty common thing to want to do, so as long as we have clear guidelines/instructions on how to use someone else's restarts, what to do if you do need to change the model date etc.

