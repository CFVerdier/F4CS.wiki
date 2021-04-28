F4CS currently supports two SMT solvers: Z3 and dReal. 

Z3 is suitable for polynomial systems and solutions, whereas dReal extends to transedenstal functions, with the trade-off that it implements a delta-decidability procedure, and therefore 'tight' inequalities cannot always be proven. Many of the specification classes (e.g. reach-while-stay) in this tool are developed with this restriction in mind.  

## Z3
To use Z3, simply set the `smt_options` key of the specification (sub)class to be:
```
smt_options = {'solver': 'Z3'}
```

## dReal
The current implementation does not use the Python API, as Windows is not supported. Instead, the SMT files are written to a file and dReal is called on a system level or called through Docker. Therefore, **additional path arguments are required**.

To use dReal, set the `smt_options` key of the specification (sub)class as follows:
```
# path where the SMT files will be stored
path = '/your_path'

# Path of dReal (Mac/Linux only)
dReal_path = '/your_dReal_path'  # e.g. '/opt/dreal/4.18.02.2/bin/dreal'

# Set the SMT options
smt_options = {'solver': 'dReal',
               'path': path,
               'dReal_path': dReal_path  # Path of dReal. Only for Mac/Linux
               'dReal_precision': 0.01,  # Optional: delta precision. See dReal documentation
               }
```
Required arguments:
- `path`: The path where the SMT files will be stored. This must be an existing path.

Required arguments for Linux/ Mac:"
- `dReal_path`: path of your dReal installation.

Optional arguments:
- `dReal_precision`: the delta precision/numerical error bound, see the dReal documentation for more details. Default: `0.001`.
- `t_max`: Maximum time the SMT solver is allowed to run. After this time, the process is stopped and a time-out is returned. Default: `None`.

