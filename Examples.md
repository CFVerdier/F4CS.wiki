# Simple integrator system
This example is implemented in `examples/simple.py`.

In this example, we are going to synthesize a linear controller that enforces the [reach-while-stay specification](https://github.com/CFVerdier/F4CS/wiki/Specifications#reach-while-stay-rws) for a simple integrator system. First, import the required tools. In this case, we want to define our (symbolic) dynamics using sympy, use the RWS specification, and use the template-based synthesis:
```
import sympy as sp
from f4cs.specifications.reach_while_stay import RWS
from f4cs.synthesis import TBS
```
Next, we define our (symbolic) state and input variables, system dynamics, and the intervals for the RWS specification:
```
# Define state and input variables
var_list = x1, x2 = sp.symbols('x1,x2')
input_list = u1, = sp.symbols('u1,')

# Define your Dynamics
f_sym = sp.Matrix([x2, u1])  # Column vector

# RWS specification
S_list = [[-15, 15], [-15, 15]]
I_list = [[-5, 5], [-5, 5]]
O_list = [[-0.5, 0.5], [-0.5, 0.5]]
```
Since this is a very simple system, we already have a good idea what the controller and Lyapunov Barrier function (LBF) should/could look like, namely a linear controller and a quadratic LBF:
```
# Create a vector of constants for the template, as well as a symbolic variant
constants = [1, 1, 1, 1, 1, 1]
p = sp.symbols('p0:{}'.format(len(constants)))

# Define a controller and certificate function template
k_template = sp.Array([p[0]*x1+p[1]*x2])
v_template = p[2]*x1**2+p[3]*x2**2+p[4]*x1*x2+p[5]

# Create a template dictionary. If 'constants' is kept empty, default values
# are used.
template = {'controller': k_template,
            'certificate': v_template,
            'parameters': p,
            'values': constants  # optional. Otherwise, initialized with zeros
            }
```
Since we are dealing with a polynomial system and a polynomial LBF, we can use Z3 for the verification (see also the [wiki on SMT solvers](https://github.com/CFVerdier/F4CS/wiki/SMT-solvers):
```
# Use Z3
smt_options = {'solver': 'Z3'}
```
Next, set all the options for the solver and initialize the controller and the tool:
```
options = {'variables': var_list,  # tuple of symbolic variables
           'inputs': input_list,  # tuple of symbolic inputs
           'system': f_sym,  # symbolic equations of motion
           'S_list': S_list,  # Interval list of the safe set
           'I_list': I_list,  # Interval list of the initial set
           'O_list': O_list,  # Interval list of the goal set
           'number_samples': 1000,  # Number of (initial) samples
           # Maximum number of samples (when adding violations)
           'max_samples': 1300,
           'r_delta': 0.01,  # Inflation of the boundary
           'gamma': 0.01,  # (arbitrary) decrease of the LF
           'c': 0.01,  # (arbitrary) nonnegative parameter (see manual)
           'smt_options': smt_options,
           'epsilon': 0.1,  # Robustness buffer for the sample-based fitness
           'max_iterations': 30
           }
# Initialize specification
spec = RWS(options)
# Initialize an template-based synthesis procedure.
synthesiser = TBS(options)
```
Finally, run the tool to find a solution:
```
# Synthesize a solution.
solution = synthesiser.synthesis(spec, template)
```

# Pendulum system
Next, let us consider a non-polynomial system, namely a pendulum. For this benchmark, Z3 is not appropriate anymore, and we will use dReal. This example is implemented in `examples/pendulum.py`.

First, let us load the required modules and define the system and its specification sets:
```
import sympy as sp
from f4cs.specifications.reach_while_stay import RWS
from f4cs.synthesis import TBS

# Define state and input variables
var_list = x1, x2 = sp.symbols('x1,x2')
input_list = u1, = sp.symbols('u1,')

# Define your Dynamics
f_sym = sp.Matrix([x2, 19.6*sp.sin(x1)-16*x2+4*sp.cos(x1)*u1])

S_list = [[-6, 6], [-10, 10]]
I_list = [[-0.5, 0.5], [-0.5, 0.5]]
O_list = [[-0.05, 0.05], [-0.05, 0.05]]

# Create a vector of constants for the template, as well as a symbolic variant
constants = [1, 1, 1, 1, 1, 1]
p = sp.symbols('p0:{}'.format(len(constants)))

# Define a controller and certificate function template
k_template = sp.Array([p[0]*x1+p[1]*x2])
v_template = p[2]*x1**2+p[3]*x2**2+p[4]*x1*x2+p[5]

# Create a template dictionary. If 'constants' is kept empty, default values
# are used.
template = {'controller': k_template,
            'certificate': v_template,
            'parameters': p,
            'values': constants  # optional. Otherwise, initialized with zeros
            }
```
Next, we are setting up the SMT solver dReal (see also the [wiki on SMT solvers](https://github.com/CFVerdier/F4CS/wiki/SMT-solvers)):
```
# path where the SMT files will be stored
path = '/some_path'
# Path of dReal (Mac/Linux only)
dReal_path = '/opt/dreal/4.18.02.2/bin/dreal'
```
The remainder is similar to the simple integrator example:
```
options = {'variables': var_list,  # tuple of symbolic variables
           'inputs': input_list,  # tuple of symbolic inputs
           'system': f_sym,  # symbolic equations of motion
           'S_list': S_list,  # Interval list of the safe set
           'I_list': I_list,  # Interval list of the initial set
           'O_list': O_list,  # Interval list of the goal set
           'number_samples': 10000,  # Number of (initial) samples
           # Maximum number of samples (when adding violations)
           'max_samples': 13000,
           'r_delta': 0.01,  # Inflation of the boundary
           'gamma': 0.01,  # (arbitrary) decrease of the LF
           'c': 0.01,  # (arbitrary) nonnegative parameter (see manual)
           'smt_options': smt_options,
           'epsilon': 0.1,  # Robustness buffer for the sample-based fitness
           'max_iterations': 30
           }
# Initialize specification
spec = RWS(options)

# Initialize an template-based synthesis procedure.
synthesiser = TBS(options)

# Synthesize a solution.
solution = synthesiser.synthesis(spec, template)
```
