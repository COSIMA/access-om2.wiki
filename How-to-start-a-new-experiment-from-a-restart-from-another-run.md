For example, continuing with interannual forcing after spinning up with repeat-year forcing.
(This is how 01deg_jra55v13_iaf was started from year 40 of RYF spinup in 01deg_jra55v13_ryf8485_spinup6.)

1. git clone the control directory from experiment you are starting from and change the cloned directory name
2. cd to the cloned control directory and check out a new branch for the new experiment
3. change `GDATADIR` in `sync_output_to_gdata.sh`
4. check that `atmosphere/forcing.json` specifies the right forcing files
5. check/fix `forcing_start_date` and `forcing_end_date` in `accessom2.nml`
6. make a directory for the new experiment's output and restarts in `access-om2/archive`, copy the restart directory you want to start from there, and rename it to `restart000`
7. cd to the cloned control directory and create a symlink called `archive` that links to the directory in `access-om2/archive` you just made above
7. check/fix `FORCING_CUR_DATE` and `EXP_CUR_DATE ` in `archive/restart000/accessom2_restart.nml`
8. check/fix calendar and current model time in `archive/restart000/ocean/ocean_solo.res`

get restart and rename

Check `atmosphere/log/matmxx.pe00000.log` to see if the correct forcing files are being read.