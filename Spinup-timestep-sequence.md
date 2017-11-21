This page records the timestep sequence found to successfully spin up various configurations of ACCESS-OM2 and related models.

These can be obtained via (for example)
```
cd /g/data3/hh5/tmp/cosima/access-om2-025/025deg_jra55_ryf_spinup7
for file in output*; do grep -m 1 -A 2 years: "$file"/config.yaml | tr -s '\n' ', '; grep -m 1 timestep: "$file"/config.yaml; done
```