F4CS supports several specifications, that are detailed on this page.

# General specification class
All specifications inherent from the general `Spec` class. 

# Reach-while-stay (RWS)
The reach-while-stay (RWS) specification implies that all solutions _x_(_t_) to the closed-loop system starting from the initial set _I_ eventually reach the goal set _O_, while staying within the safe set _S_.

Currently, only hyperrectangles are supported for the sets _S, I,_ and _O_. 

To construct a RWS specification, it requires a dictionary with at least the following elements/keys:
- `S_list`: Interval list of the safe set. Example: `[[-1, 1], [-2, 2]]`
- `I_list`: Interval list of the initial set. Example: `[[-0.5, 0.5], [-1, 1]]`
- `O_list`: Interval list of the goal set. Example: `[[-0.1, 0.1], [-0.1, 0.1]]`

The following arguments are optional:
- `gamma`: The (arbitrary) decrease of the Lyapunov Barrier function. Default: `0.01`
- `rdelta`: The inflation of the boundary set. In the current implementation, the boundary of the safe set is inflated by `rdelta` to obtain a set that included the boundary. Default: `0.01`

Moreover, it inherits all the (optional) arguments from the general specification class. 