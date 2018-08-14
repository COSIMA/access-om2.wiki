# How to start from a restart from another run

For example, continuing with interannual forcing after spinning up with repeat-year forcing.

- edit `atmosphere/forcing.json` to get the right forcing files
- edit `accessom2.nml` to start from beginning of 1985
- check/fix `FORCING_CUR_DATE` and `EXP_CUR_DATE ` in `archive/restart000/accessom2_restart.nml`
- check/fix calendar and current model time in `archive/restart000/ocean/ocean_solo.res`


Check `atmosphere/log/matmxx.pe00000.log` to see if the correct forcing files are being read.

