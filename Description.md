# What can be calculated with the default settings of COSMOS
With the default setting given in the `/source` directory, the time evolution of the spacetime from a specific initial curvature fluctuation in a radiation-dominated universe can be calculated. The scalar field time evolution is not turned off, but initially set to trivially zero and remains zero through the time evolution. Parameters controlling the calculation settings and initial data can be set by editing the parameter files `par_ini.d`, `par_fmr.d`, and `par_ahf.d`. 

## Calculation domain and boundary condition

$-L\leq X\leq L$, $0\leq Y\leq L$ and $0\leq Z\leq L$, where $X$, $Y$ and $Z$ are the reference Cartesian coordinates. The boundary surface $(0<X\leq L,Y=0,0\leq Z\leq L)$ is identified to the surface $(-L\leq X< 0,Y=0,0\leq Z\leq L)$ with 
the $\pi$ rotation around $Z$ axis

![image](https://github.com/user-attachments/assets/e8150eef-bc66-43ff-8750-c79a5ddd0f8f)

## Initial curvature perturbation profile [\[1\]](#ref-1)

The initial data set is fully characterized by a curvature perturbation $\zeta$. 
Once the functional form of the curvature perturbation is specified, the growing mode solution for the long-wavelength perturbation can be explicitly written down up through the next-leading terms in the long-wavelength approximation [\[3,4\]](#ref-3). 
Please refer to Refs. [\[2-4\]](#ref-2) for how to set the initial condition from a given profile of the curvature perturbation. 
In the default setting, the functional form is given as follows:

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

$\mu=0.5$, $k^2=\sum_{i=1,2,3}k_i^2=\hat\xi_1=\sum_{i=1,2,3}\kappa_i^2=\widetilde \xi_1=100/L^2$, $\hat\xi_2=10/L^2$, $\widetilde \xi_2=15/L^2$, $\hat\xi_3=\widetilde \xi_3=0$. 

The corresponding parameters are found in the file `par_ini.d`

<img width="655" height="256" alt="image" src="https://github.com/user-attachments/assets/fba3c66e-4b52-4aab-8acf-5aa6af2c939b" />

The value of the amplitude $\mu=0.5$ is below the threshold value for PBH formation. The threshold value is between 0.91 and 0.92 as is reported in Ref. [\[1\]](#ref-1). 

## Resolution

* Coordinates \
The scale-up coordinates, which scale up the central region, are implemented (see [Scale-up non Cartesian coordinates](Scale%E2%80%90up-non%E2%80%90Cartesian-coordinates) for details). \
The extent of the scale-up can be controlled by the parameter "amp" in `par_ini.d` (0 for Cartesian). 
This is set to 10 in the default setting as follows: \
<img width="286" height="20" alt="image" src="https://github.com/user-attachments/assets/f4184095-9d33-41bd-9fdf-93e2081f06f5" /> 

* Number of grids \
The initial resolution setting is 60 grid points for the length $L$. One can change the number of grids by changing the corresponding parameters in the file `par_ini.d` \
![image](https://github.com/user-attachments/assets/064f3126-229a-404b-9ab1-58276a14c42d) 

* Mesh refinement \
One may have to change the number of grids for the higher mesh refinement layers (see [Fixed mesh refinement](Fixed-mesh-refinement) for details). The corresponding parameters are given in the file `par_fmr.d`. \
![image](https://github.com/user-attachments/assets/8666f1d6-fc74-48b6-9ccf-ab6c44ba140d) \
Two additional layers will be introduced with the default setting. The parameter values indicate the number of grids in the lower layer before introducing the refined higher layer. The 2 additional layers for the mesh refinement are introduced when the value of the lapse function at the origin reduces to 0.3 and 0.15. These values of the lapse function can be controlled by the corresponding parameters in the file `par_fmr.d`. \
![image](https://github.com/user-attachments/assets/67390dc9-d2fa-403e-9474-f08c5695d063) 

## Apparent horizon finder and excision

See [Apparent horizon finder and excision](Apparent-horizon-finder-and-excision) for details. In the default setting, the apparent horizon search is turned on when the calculation time reaches the time indicated by "AHFstart" or the highest mesh refinement layer is introduced. 
The parameter "AHFstart" is controlled by the first parameter in `par_ahf.d`. The condition for starting the apparent horizon search is explicitly written as \
<img width="541" height="125" alt="image" src="https://github.com/user-attachments/assets/b36444c2-e7cd-4890-b410-d7a0e972aca4" /> \
in `cosmos.cpp`. 
The search is performed only in the highest layer that has already been introduced. Once an apparent horizon is found, no more mesh-refinement layers will be introduced. 

## How to start the calculation from intermediate output data

In the default setting, output files are generated every 0.5 time interval. The time interval is controlled by the parameters "parameters for output" in `par_ini.d` shown below: \
<img width="595" height="137" alt="image" src="https://github.com/user-attachments/assets/09aa034e-6e5e-4b13-85af-1ab50e8b7cfe" /> \
The output file `out_all.dat` includes all the dynamical variables needed for restarting the simulation. 
This file is overwritten every time. 
To restart the simulation, one has to specify the initial data file for the restart and set the control parameter in `par_ini.d` to 1 from 0 as follows: \
<img width="467" height="118" alt="image" src="https://github.com/user-attachments/assets/2d27b3fc-deac-4905-8122-0a3aaf5d0dbe" /> \
where `ini_all.dat` is the renamed file from `out_all.dat` in the previous calculation. 


## Output files expected to be generated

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


## References


<a id="ref-1"></a>[1]:
 C.-M. Yoo, Phys. Rev. D 110 (2024) 043526 arXiv:2403.11147, Primordial black hole formation from a nonspherical density profile with a
misaligned deformation tensor

<a id="ref-2"></a>[2]:
 C.-M. Yoo, T. Harada, and H. Okawa, (2020), arXiv:2004.01042, Threshold of Primordial
Black Hole Formation in Nonspherical Collapse.

<a id="ref-3"></a>[3]:
M. Shibata and M. Sasaki, Phys. Rev. D60, 084002
(1999), arXiv:gr-qc/9905064, Black hole formation in the Friedmann universe: Formulation and computation in numerical relativity. 

<a id="ref-4"></a>[4]:
 T. Harada, C.-M. Yoo, T. Nakama, and Y. Koga, Phys.
Rev. D91, 084057 (2015), arXiv:1503.03934, Cosmological long-wavelength solutions and primordial black hole formation. 