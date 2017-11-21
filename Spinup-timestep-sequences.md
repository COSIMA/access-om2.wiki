This page records the timestep sequence found to successfully spin up various configurations of ACCESS-OM2 and related models.

These can be updated via (for example)
```bash
cd /g/data3/hh5/tmp/cosima/access-om2-025/025deg_jra55_ryf_spinup7
echo "## $PWD"; echo -e '| years | months | days | timestep |\n| --- | --- | --- | --- |'; for file in output*; do echo -n '|'; grep -m 1 -A 2 years: "$file"/config.yaml | tr -s '\n' '| '; grep -m 1 timestep: "$file"/config.yaml | tr -s '\n' ' '; echo '|'; done
```

## /g/data3/hh5/tmp/cosima/access-om2-025/025deg_jra55_ryf_spinup7
| years | months | days | timestep |
| --- | --- | --- | --- |
| years: 1| months: 0| days: 0|      timestep: 600 |
| years: 1| months: 0| days: 0|      timestep: 600 |
| years: 1| months: 0| days: 0|      timestep: 900 |
| years: 1| months: 0| days: 0|      timestep: 900 |
| years: 1| months: 0| days: 0|      timestep: 1350 |
| years: 1| months: 0| days: 0|      timestep: 1800 |
| years: 1| months: 0| days: 0|      timestep: 1800 |
| years: 1| months: 0| days: 0|      timestep: 1800 |

## /g/data3/hh5/tmp/cosima/access-om2/1deg_jra55v13_ryf0304_spinup_A
| years | months | days | timestep |
| --- | --- | --- | --- |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 3600 |
| years: 2| months: 0| days: 0|      timestep: 5400 |
| years: 2| months: 0| days: 0|      timestep: 5400 |

