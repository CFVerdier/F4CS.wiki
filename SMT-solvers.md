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
path = '/you_path'

# Path of dReal (Mac/Linux only)
dReal_path = '/your_dReal_path'  # e.g. '/opt/dreal/4.18.02.2/bin/dreal'

# Set the SMT options
smt_options = {'solver': 'dReal', 'path': path,
               'dReal_path': dReal_path  # Path of dReal. Only for Mac/Linux
               'dprecision': 0.01,  # Optional: delta precision. See dReal documentation
               }
```
The `dprecision` key denotes the delta precision and is optional argument. See the dReal documentation for more details.
The `dReal_path` key denotes the path of your dReal installation, and is only required for Mac/Linux systems. 

