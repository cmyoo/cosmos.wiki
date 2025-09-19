## What can be calculated with the default settings of COSMOS
With the default setting, the time evolution of the spacetime from a specific initial curvature fluctuation in a radiation-dominated universe can be calculated. 

### Calculation domain and boundary condition

$-L\leq X\leq L$, $0\leq Y\leq L$ and $0\leq Z\leq L$, where $X$, $Y$ and $Z$ are the reference Cartesian coordinates. The boundary surface $(0<X\leq L,Y=0,0\leq Z\leq L)$ is identified to the surface $(-L\leq X< 0,Y=0,0\leq Z\leq L)$ with 
the $\pi$ rotation around $Z$ axis

![image](https://github.com/user-attachments/assets/e8150eef-bc66-43ff-8750-c79a5ddd0f8f)

### Initial curvature perturbation profile (https://arxiv.org/abs/2403.11147)

$$\begin{align}
  \zeta=&-\mu\Bigl[1+\frac{1}{2}\left(k_1^2(X+Y)^2/2+k_2^2(X-Y)^2/2+k_3^2Z^2\right)+\frac{1}{4}\left(k_1^2(X+Y)^2/2+k_2^2(X-Y)^2/2+k_3^2Z^2\right)^2
\\
&+\frac{1}{280}k^2R^2\left(9\kappa_1^2-\kappa_2^2-\kappa_3^2\right)X^2+(\kappa_1^2-9\kappa_2^2+\kappa_3^2)Y^2+(\kappa_1^2+\kappa_2^2-9\kappa_3^2)Z^2\Bigr]^{-1}\exp\left[-\frac{1}{2880}k^6R^6\right], 
\end{align}$$

where

$$\begin{align}
  R^2=&X^2+Y^2+Z^2,\\
  k_1^2=&\frac{1}{3}\left(\hat\xi_1+3\hat\xi_2+\hat\xi_3\right),\\
k_2^2=&\frac{1}{3}\left(\hat\xi_1-3\hat\xi_2+\hat\xi_3\right),\\
k_3^2=&\frac{1}{3}\left(\hat\xi_1-2\hat\xi_3\right),\\
\kappa_1^2=&\frac{1}{3}\left(\widetilde \xi_1+3\widetilde \xi_2+\widetilde \xi_3\right),\\
\kappa_2^2=&\frac{1}{3}\left(\widetilde \xi_1-3\widetilde \xi_2+\widetilde \xi_3\right),\\
\kappa_3^2=&\frac{1}{3}\left(\widetilde \xi_1-2\widetilde \xi_3\right) 
\end{align}$$

with

$k^2=\sum_{i=1,2,3}k_i^2=\hat\xi_1=\sum_{i=1,2,3}\kappa_i^2=\widetilde \xi_1=100/L^2$, $\hat\xi_2=10/L^2$, $\widetilde \xi_2=15/L^2$, $\hat\xi_3=\widetilde \xi_3=0$. 

The corresponding parameters are found in the file `par_ini.d`

<img width="655" height="256" alt="image" src="https://github.com/user-attachments/assets/fba3c66e-4b52-4aab-8acf-5aa6af2c939b" />

### Resolution

The initial resolution setting is 60 grid points for the length $L$. One can change the number of grids by changing the corresponding parameters in the file `par_ini.d`

![image](https://github.com/user-attachments/assets/064f3126-229a-404b-9ab1-58276a14c42d)

One may have to change the number of grids for the higher mesh refinement layers. The corresponding parameters are given in the file `par_fmr.d`. 

![image](https://github.com/user-attachments/assets/8666f1d6-fc74-48b6-9ccf-ab6c44ba140d)

Two additional layers will be introduced with the default setting. The parameter values indicate the number of grids in the lower layer before introducing the refined higher layer. The 2 additional layers for the mesh refinement are introduced when the value of the lapse function at the origin reduces to 0.3 and 0.15. These values of the lapse function can be controlled by the corresponding parameters in the file `par_fmr.d`. 

![image](https://github.com/user-attachments/assets/67390dc9-d2fa-403e-9474-f08c5695d063)

### Apparent horizon finder and excision

See [Apparent horizon finder and excision](Apparent-horizon-finder-and-excision) for details. In the default setting, the apparent horizon search is turned on when the calculation time reaches the time indicated by "AHFstart" or the highest mesh refinement layer is introduced. 
The parameter "AHFstart" is controlled by the first parameter in `par_ahf.d`. The condition for starting the apparent horizon search is explicitly written as

<img width="541" height="125" alt="image" src="https://github.com/user-attachments/assets/b36444c2-e7cd-4890-b410-d7a0e972aca4" />

in `cosmos.cpp`. 
The search is performed only in the highest layer that has already been introduced. Once an apparent horizon is found, no more mesh-refinement layers will be introduced. 

### How to start the calculation from intermediate output data


### Output files expected to be generated
* `out_AHfig.dat`: Shape of the apparent horizon
* `out_AH.dat`: Time evolution of geometrical variables of the apparent horizon
* `out_jkz.dat`: Variables on $z$-axis as functions of $z$
* `out_jyl.dat`: Variables on $y$-axis as functions of $y$
* `out_xkl.dat`: Variables on $x$-axis as functions of $x$
* `out_xyl.dat`: Variables on $xy$-plane as functions of $x$ and $y$
* `out_xkz.dat`: Variables on $xz$-plane as functions of $x$ and $z$
* `out_const.dat`: Time evolution of constraint violations
* `out_all.dat`: Data file that can be used as an initial data file to continue the time evolution
* (Only for examples) `out_diff.dat`: The differences from the expected values listed in `exp_jkz.dat`. 
