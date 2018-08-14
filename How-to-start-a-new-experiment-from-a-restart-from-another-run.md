For example, continuing with interannual forcing after spinning up with repeat-year forcing.
(This is how 01deg_jra55v13_iaf was started from year 40 of RYF spinup in 01deg_jra55v13_ryf8485_spinup6.)

1. git clone the run you are starting from and change the dir name
2. cd to the cloned dir and check out a new branch for the new experiment
3. set `GDATADIR` in `sync_output_to_gdata.sh`
4. edit `atmosphere/forcing.json` to get the right forcing files
5. edit `accessom2.nml` to start from beginning of 1985
6. check/fix `FORCING_CUR_DATE` and `EXP_CUR_DATE ` in `archive/restart000/accessom2_restart.nml`
7. check/fix calendar and current model time in `archive/restart000/ocean/ocean_solo.res`


Check `atmosphere/log/matmxx.pe00000.log` to see if the correct forcing files are being read.
