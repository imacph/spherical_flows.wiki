The PDE hydrodynamics problem is ultimately represented with a $\ell_{\text{max}} \times \ell_{\text{max}}$ block matrix comprised of $N\times N$ sub-matrices, each corresponding to the radial discretization of the equations for a single potential function coefficient with $N$ gridpoints/spectral functions.   

```python
class Matrix_builder(self,n_rad_max,rad_ratio,m,l_max,
                    radial_endpoint_inclusive=True,
                    stress_free_icb=False,stress_free_cmb=False,
                    radial_method="chebyshev",radial_grid=None)
```

Class to construct the block matrix representation of the PDE. 

```
n_rad_max = resolution of radial discretization (number of gridpoints or polynomial truncation order)

rad_ratio = spherical shell aspect ratio 

m = spherical harmonic order of the system

l_max = truncation spherical harmonic degree

radial_endpoint_inclusive (default True) = radial grid includes the end points
 (will be necessary to exclude them for eigenvalue problems [not yet implemented in code] ) 

stress_free_icb (default False) = stress boundary conditions instead of Dirichlet at the inner sphere [not yet implemented in code]
stress_free_cmb (default False) = stress boundary conditions instead of Dirichlet at the outer sphere [not yet implemented in code]

radial_method = "chebyshev" Chebyshev pseudospectral method or "finite_difference" second order finite difference scheme
radial_grid = specify a custom radial grid (default is Chebyshev collocation points) [not yet implemented in code]
```
