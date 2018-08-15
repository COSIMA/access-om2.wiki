For example, continuing with interannual forcing after spinning up with repeat-year forcing.
(This is how 01deg_jra55v13_iaf was started from year 40 in the RYF 01deg_jra55v13_ryf8485_spinup6.)

1. git clone the control directory from experiment you are starting from and change the cloned directory name
2. cd to the cloned control directory and check out a new branch for the new experiment
3. change `GDATADIR` in `sync_output_to_gdata.sh`
4. check that `atmosphere/forcing.json` specifies the right forcing files (NB: wildcards such as `*` cannot be used following [this commit](https://github.com/OceansAus/libaccessom2/commit/5ec57165fb132cc28ecba5344701a1bc3cbac10d))
5. check/fix `forcing_start_date` and `forcing_end_date` in `accessom2.nml`
6. make a directory for the new experiment's output and restarts in `access-om2/archive`
7. cd to the cloned control directory and create a symbolic link called `archive` that links to the directory in `access-om2/archive` you just made above
8. Copy the restart directory you want to start from into this new directory in `access-om2/archive`, and rename it `restart000`
9. check/fix `FORCING_CUR_DATE` and `EXP_CUR_DATE ` in `archive/restart000/accessom2_restart.nml`
10. check/fix calendar and current model time in `archive/restart000/ocean/ocean_solo.res`
11. For the first run you'll need to set `use_restart_time = .false.` in `ice/cice_in.nml`.
12. After the first run you'll need to set `use_restart_time = .true.` in `ice/cice_in.nml`.

Check `archive/output*/atmosphere/log/matmxx.pe00000.log` to see if the correct forcing files are being read. Also check that `archive/output*/ice/OUTPUT` file dates are correct and that `archive/output*/ocean/time_stamp.out` is correct.