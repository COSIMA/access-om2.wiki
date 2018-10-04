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
