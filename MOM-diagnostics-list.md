# MOM diagnostics list

## How it was obtained
Table was produced by this script (named `parse.py`):
```
   from flint.project import Project

   proj = Project(verbose=True)
   proj.parse('mom5/mom5')
```
Ran the script (`python` works find if 3.x is installed):
```
   python3 parse.py > out
```
Then greped the output with this:
```
   grep -e "^mom5" -e "= *register_diag_field" out > fields
```