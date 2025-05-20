

```python
class Boundary_rhs_builder(bc_list,odd_flag)
```

Class to build right hand side (rhs) vectors from lists specifying boundary conditions for the values of the potential coefficient functions $Z_\ell^m$ and $W_\ell^m$ as well as $\dfrac{dW_\ell^m}{dr}$ at either end of the radial domain [r_start,r_end]. 


```python
bc_list = [[field, point, degree, value], [field, point, degree, value], ...]

field in ['tor', 'pol', 'dr_pol']; tor = toroidal, pol = poloidal, dr_pol = radial derivative of poloidal
point in ['t','b']; 't' = top (r_end), 'b' = bottom (r_start)
degree = integer spherical harmonic degree
value = desired boundary value
```

Multiple Dirichlet boundary conditions can be set by passing multiple lists in the bc_list corresponding possibly to different potential coefficients at different end points and spherical harmonic degrees. 

```python
odd_flag in ['tor','pol']
```

Selects which potential field is represented in odd spherical harmonic degrees, the other will be represented in even spherical harmonic degrees ([symmetry classes of coefficient functions](https://github.com/imacph/spherical_flows/wiki/Separation-of-potential-coefficient-function-symmetry-classes)).

## Methods



