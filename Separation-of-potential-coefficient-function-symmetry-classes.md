The set of ODEs at the center of the numerical method can be expressed as two equations for each distinct pair of spherical harmonic degree and order $(\ell,m)$

$$\tag{A.1}{A_\ell^m Z_\ell^m = C_\ell^m W_{\ell-1}^m + D_\ell^m W_{\ell+1}^m}$$
$$\tag{A.2}{A_\ell^m B_\ell^m W_\ell^m = C_\ell^m Z_{\ell-1}^m + D_\ell^m Z_{\ell+1}^m}$$

The form of this set of equations suggests a natural ordering of the coefficient functions in a solution vector, one which only gives rise to nearest neighbor coupling in the block matrix system

$$\left[ \begin{array}{ccccc}
1 & 2 & 3 & 4 & 5 & 6
\end{array}
right]$$
