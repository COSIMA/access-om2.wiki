This page records the timestep sequence found to successfully spin up various configurations of ACCESS-OM2 and related models.

These can be updated via (for example)
```bash
cd /g/data3/hh5/tmp/cosima/access-om2-025/025deg_jra55_ryf_spinup7
echo "## $PWD"; echo -e '| run | years | months | days | timestep |\n| --- | --- | --- | --- | --- |'; for file in output*; do echo -n "| $file |"; grep -m 1 -A 2 years: "$file"/config.yaml | tr -s '\n' '| '; grep -m 1 timestep: "$file"/config.yaml | tr -s '\n' ' '; echo '|'; done
```

## /g/data3/hh5/tmp/cosima/access-om2-025/025deg_jra55_ryf_spinup7
| run | years | months | days | timestep |
| --- | --- | --- | --- | --- |
| output000 | years: 1| months: 0| days: 0| timestep: 600 |
| output001 | years: 1| months: 0| days: 0| timestep: 600 |
| output002 | years: 1| months: 0| days: 0| timestep: 900 |
| output003 | years: 1| months: 0| days: 0| timestep: 900 |
| output004 | years: 1| months: 0| days: 0| timestep: 1350 |
| output005 | years: 1| months: 0| days: 0| timestep: 1800 |
| output006 | years: 1| months: 0| days: 0| timestep: 1800 |
| output007 | years: 1| months: 0| days: 0| timestep: 1800 |


## /g/data3/hh5/tmp/cosima/access-om2/1deg_jra55v13_ryf0304_spinup_A
| run | years | months | days | timestep |
| --- | --- | --- | --- | --- |
| output000 | years: 2| months: 0| days: 0| timestep: 3600 |
| output001 | years: 2| months: 0| days: 0| timestep: 3600 |
| output002 | years: 2| months: 0| days: 0| timestep: 3600 |
| output003 | years: 2| months: 0| days: 0| timestep: 3600 |
| output004 | years: 2| months: 0| days: 0| timestep: 3600 |
| output005 | years: 2| months: 0| days: 0| timestep: 3600 |
| output006 | years: 2| months: 0| days: 0| timestep: 3600 |
| output007 | years: 2| months: 0| days: 0| timestep: 3600 |
| output008 | years: 2| months: 0| days: 0| timestep: 3600 |
| output009 | years: 2| months: 0| days: 0| timestep: 3600 |
| output010 | years: 2| months: 0| days: 0| timestep: 3600 |
| output011 | years: 2| months: 0| days: 0| timestep: 3600 |
| output012 | years: 2| months: 0| days: 0| timestep: 3600 |
| output013 | years: 2| months: 0| days: 0| timestep: 3600 |
| output014 | years: 2| months: 0| days: 0| timestep: 3600 |
| output015 | years: 2| months: 0| days: 0| timestep: 3600 |
| output016 | years: 2| months: 0| days: 0| timestep: 3600 |
| output017 | years: 2| months: 0| days: 0| timestep: 3600 |
| output018 | years: 2| months: 0| days: 0| timestep: 3600 |
| output019 | years: 2| months: 0| days: 0| timestep: 3600 |
| output020 | years: 2| months: 0| days: 0| timestep: 3600 |
| output021 | years: 2| months: 0| days: 0| timestep: 3600 |
| output022 | years: 2| months: 0| days: 0| timestep: 3600 |
| output023 | years: 2| months: 0| days: 0| timestep: 3600 |
| output024 | years: 2| months: 0| days: 0| timestep: 3600 |
| output025 | years: 2| months: 0| days: 0| timestep: 3600 |
| output026 | years: 2| months: 0| days: 0| timestep: 3600 |
| output027 | years: 2| months: 0| days: 0| timestep: 3600 |
| output028 | years: 2| months: 0| days: 0| timestep: 3600 |
| output029 | years: 2| months: 0| days: 0| timestep: 3600 |
| output030 | years: 2| months: 0| days: 0| timestep: 3600 |
| output031 | years: 2| months: 0| days: 0| timestep: 3600 |
| output032 | years: 2| months: 0| days: 0| timestep: 3600 |
| output033 | years: 2| months: 0| days: 0| timestep: 3600 |
| output034 | years: 2| months: 0| days: 0| timestep: 3600 |
| output035 | years: 2| months: 0| days: 0| timestep: 3600 |
| output036 | years: 2| months: 0| days: 0| timestep: 3600 |
| output037 | years: 2| months: 0| days: 0| timestep: 3600 |
| output038 | years: 2| months: 0| days: 0| timestep: 3600 |
| output039 | years: 2| months: 0| days: 0| timestep: 3600 |
| output040 | years: 2| months: 0| days: 0| timestep: 3600 |
| output041 | years: 2| months: 0| days: 0| timestep: 3600 |
| output042 | years: 2| months: 0| days: 0| timestep: 3600 |
| output043 | years: 2| months: 0| days: 0| timestep: 3600 |
| output044 | years: 2| months: 0| days: 0| timestep: 3600 |
| output045 | years: 2| months: 0| days: 0| timestep: 3600 |
| output046 | years: 2| months: 0| days: 0| timestep: 3600 |
| output047 | years: 2| months: 0| days: 0| timestep: 3600 |
| output048 | years: 2| months: 0| days: 0| timestep: 3600 |
| output049 | years: 2| months: 0| days: 0| timestep: 3600 |
| output050 | years: 2| months: 0| days: 0| timestep: 3600 |
| output051 | years: 2| months: 0| days: 0| timestep: 3600 |
| output052 | years: 2| months: 0| days: 0| timestep: 3600 |
| output053 | years: 2| months: 0| days: 0| timestep: 3600 |
| output054 | years: 2| months: 0| days: 0| timestep: 3600 |
| output055 | years: 2| months: 0| days: 0| timestep: 3600 |
| output056 | years: 2| months: 0| days: 0| timestep: 5400 |
| output057 | years: 2| months: 0| days: 0| timestep: 5400 |
| output058 | years: 2| months: 0| days: 0| timestep: 5400 |
| output059 | years: 2| months: 0| days: 0| timestep: 5400 |
| output060 | years: 2| months: 0| days: 0| timestep: 5400 |
| output061 | years: 2| months: 0| days: 0| timestep: 5400 |
| output062 | years: 2| months: 0| days: 0| timestep: 5400 |
