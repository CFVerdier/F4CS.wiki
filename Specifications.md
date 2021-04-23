F4CS supports several specifications, that are detailed on this page.

# General specification class
All specifications inherent from the general `Specification` class. To construct any specification, it requires a dictionary with at least the following elements/keys:
- `variables`: tuple of symbolic variables of the system. Example: `sympy.symbols('x1, x2')`
- `inputs`: tuple of symbolic inputs of the system. Example: `sympy.symbols('u1,')`
- `system`: Symbolic expression of the system dynamics. Example: `sympy.Matrix([x2, u1])`

The following argument are technically optional, but strongly depend on the use-case:
- `smt_options`:  A dictionary that specifies the SMT solver options, see the [wiki on SMT solver](https://github.com/CFVerdier/F4CS/wiki/SMT-solvers). Default: ` {"solver": 'Z3'}`. **The default is only suitable for polynomial systems and solutions**

Finally, the following arguments are truly optional (provided you like their default value):
- `number_samples`: The number of (initial) samples the specification conditions are tested on. Default: `10000`.
- `max_samples`: The maximal number of samples considered. When counterexamples are added, the number of samples increases. This number determines the maximum number of samples. Other samples are discarded in a first-in, first-out fashion. Default: `11000`.
- `epsilon`: Robustness buffer for the sample-based fitness/cost function. In order to produce more robust candidates on basis of the optimization w.r.t. the sample-based fitness (so that the SMT verification is more likely to succeed), the conditions are strengthened with this parameter. **Use with caution**, as nonzero values could yield to the non-existence of solutions. Default `0`. 
- `c`: Arbitrary small constant to transform strict inequalities to non-strict inequalities. Default: `0.01`.

## Systems with uncertainties
If the system is subjected to uncertainties, this can be passed by including the following keys:
- `uncertainties`: List of symbolic disturbances. Example: `sympy.symbols('w1, w2')`.
- `uncertainty_list`: Interval list of the safe set. Example: `[[-0.1, 0.1], [-0.2, 0.2]]`.
As example, the system dynamics are given by `sympy.Matrix([x2+w1, u1+w2])`

# Reach-while-stay (RWS)
The reach-while-stay (RWS) specification `RWS` implies that all solutions _x_(_t_) to the closed-loop system starting from the initial set _I_ eventually reach the goal set _O_, while staying within the safe set _S_.

Currently, only hyperrectangles are supported for the sets _S, I,_ and _O_. 

To construct a RWS specification, it requires a dictionary with at least the following elements/keys:
- `S_list`: Interval list of the safe set. Example: `[[-1, 1], [-2, 2]]`
- `I_list`: Interval list of the initial set. Example: `[[-0.5, 0.5], [-1, 1]]`
- `O_list`: Interval list of the goal set. Example: `[[-0.1, 0.1], [-0.1, 0.1]]`

The following arguments are optional:
- `gamma`: The (arbitrary) decrease of the Lyapunov Barrier function. Default: `0.01`
- `r_delta`: The inflation of the boundary set. In the current implementation, the boundary of the safe set is inflated by this value to obtain a set that included the boundary. Default: `0.01`

Moreover, it inherits all the (optional) arguments from the general specification class. This includes the possibility of [uncertainties](Specifications#systems-with-uncertainties).