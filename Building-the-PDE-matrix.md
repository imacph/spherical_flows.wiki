The PDE hydrodynamics problem is ultimately represented with a block matrix comprised of $N\times N$ sub-matrices, each corresponding to the radial discretization of the equations for a single potential function coefficient with $N$ gridpoints/spectral functions.   

```python
class Matrix_builder(self,n_rad_max,rad_ratio,m,l_max,
                    radial_endpoint_inclusive=True,
                    stress_free_icb=False,stress_free_cmb=False,
                    radial_method="chebyshev",radial_grid=None)
```


```
n_rad_max = resolution of radial discretization (number of gridpoints or polynomial truncation order)
rad_ratio = spherical shell aspect ratio 
m = spherical harmonic order of the system
l_max = truncation spherical harmonic degree

radial_method = "chebyshev" Chebyshev pseudospectral method 
                  or "finite_difference" second order finite difference scheme


[not yet implemented in code]
radial_endpoint_inclusive (default True) = radial grid includes the end points
 (will be necessary to exclude them for eigenvalue problems) 
stress_free_icb (default False) = stress boundary conditions instead of Dirichlet at the inner sphere 
stress_free_cmb (default False) = stress boundary conditions instead of Dirichlet at the outer sphere 
radial_grid = specify a custom radial grid (default is Chebyshev collocation points) 
```
Class to construct the block matrix representation of the PDE. 

## PDE matrix generation methods

```python
Matrix_builder.gen_PDE_matrix(odd_flag,for_freq,ek)
```
Builds the block matrix representation of the PDE. 
```
for_freq = solution oscillation frequency
ek = Ekman number
```
```
odd_flag in ['tor','pol']
```
Selects which potential field is represented in odd spherical harmonic degrees, the other will be represented in even spherical harmonic degrees ([symmetry classes of coefficient functions](https://github.com/imacph/spherical_flows/wiki/Symmetry-classes-of-the-coefficient-functions)).


***

```python
Matrix_builder.gen_block_row(field,l,for_freq,ek)
```
Generates the three block matrices for a given row (degree l), due to the structure of the system of equations, the overall matrix has a [block-tridiagonal structure](https://github.com/imacph/spherical_flows/wiki/Symmetry-classes-of-the-coefficient-functions).
```
field in ['toroidal','poloidal'] = coefficient type corresponding to the diagonal block matrix of the row
l = spherical harmonic degree of block matrix row
for_freq = oscillation frequency of solution
ek = Ekman number
```

## radial discretization methods


```python
Matrix_builder.gen_deriv_mats()
```
Generates the discretized representations of the radial derivatives.  The argument `radial_method` that is passed to the `Matrix_builder` on instantiation controls which type of discretization is used in this method.  

### Chebyshev Discretization

If `radial_method == 'chebyshev'` then a pseudospectral Chebyshev polynomial expansion is used for the radial discretization.  The coefficient functions are represented as follows

$$Z_\ell^m(r) = \sum_{n=0}^N (Z_\ell^m)_n T_n(x(r))$$

where $T_n(x) = \cos(n\cos^{-1}(x))$ is a [Chebyshev polynomial](https://en.wikipedia.org/wiki/Chebyshev_polynomials) of order $N$
