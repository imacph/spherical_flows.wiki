

```python
class Boundary_rhs_builder(n_rad_max,rad_ratio,m,l_max)
```

```python
n_rad_max = number of radial grid points
rad_ratio = aspect ratio of the spherical shell r_start/r_end
m = spherical harmonic order of system
l_max = truncation spherical harmonic degree
```

Class to build right hand side (rhs) vectors from lists specifying boundary conditions for the values of the potential coefficient functions $Z_\ell^m$ and $W_\ell^m$ as well as $\dfrac{dW_\ell^m}{dr}$ at either end of the radial domain [r_start,r_end]. 

## gen_rhs method


```python
Boundary_rhs_builder.gen_rhs(self,bc_list,odd_flag)
```

This method generates the right-hand side vector from boundary condition lists. Multiple Dirichlet boundary conditions can be set by passing multiple lists in the bc_list, possibly corresponding to different potential coefficients at different end points and spherical harmonic degrees. 

```python
bc_list = [[field, point, degree, value], [field, point, degree, value], ...]

field in ['tor', 'pol', 'dr_pol']; tor = toroidal, pol = poloidal, dr_pol = radial derivative of poloidal
point in ['t','b']; 't' = top (r_end), 'b' = bottom (r_start)
degree = integer spherical harmonic degree
value = desired boundary value
```

```python
odd_flag in ['tor','pol']
```
Selects which potential field is represented in odd spherical harmonic degrees, the other will be represented in even spherical harmonic degrees ([symmetry classes of coefficient functions](https://github.com/imacph/spherical_flows/wiki/Symmetry-classes-of-the-coefficient-functions)).


