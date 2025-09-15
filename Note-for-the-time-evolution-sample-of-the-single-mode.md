# Note for the time evolution sample for the single mode perturbation

We solve the hydro-dynamic equations by a central scheme briefly explained in ...
As a first check, let us compare our non-linear calculation with a linear perturbation solution. 
The linear perturbation equations and useful gauge invariant variables are summarized in Appendix. 
For simplicity, we consider the following single-mode perturbation:

$$
\Phi(t,\vec x)=\mathcal A f(t)g(\vec x)=\mathcal A f(t) \sum_{i=1}^3 \cos(k x_i), \quad (1)
$$

<a id="eq-Phisol"></a>

where each component $x_i$ denotes the spatial coordinates $x$, $y$ and $z$, 
and $f(t)$ gives the growing mode solution of the master equation [(B23)](#eq-forPhi). 
In the following calculation, we set $w=1/3$, $k=\pi/L$, $H_{\rm i}=2/L$ and $\mathcal A=0.01$, 
where $H_{\rm i}$ and $L$ are the initial Hubble parameter and the size of the numerical box. 
The initial scale factor is set to be 1. 
The calculation is performed in the domain $-L\leq x\leq L$, $0\leq y\leq L$ and $0\leq z\leq L$ 
The coordinate length $L$ is covered by 36 grid points with grids on both ends.  
The gauge is fixed by $\alpha=\beta^i=0$ for convenience in comparison with linear perturbation. 
We note that the initial configurations of the fluid dynamical variables are 
set so that the constraint equations [(A5)](#eq-hamcon) and [(A6)](#eq-momcon) are satisfied. 
That is, we need not solve the constraint equations but calculate 
the value of $S_0=\sqrt{\gamma}E$ and $S_i=\sqrt{\gamma}p_i$ from the geometrical variables through 
constraint equations [(A5)](#eq-hamcon) and [(A6)](#eq-momcon). 

Let us compare our result with that given by the linearized equations. 
In [Figure 1](#fig-kap), we show the value of $\kappa$ defined by 

$$
\kappa=-\frac{K+3H}{3H}. 
$$

The deviation between the numerical solution and the linearized solution can be 
regarded as the effect of the non-linearity. 

<a id="fig-kap"></a>

<img width="520" height="327" alt="image" src="https://github.com/user-attachments/assets/3dc7cbfd-41f9-4c5a-9e13-754529f42abf" />

Figure 1: The value of $\kappa$ on $x$ axis is depicted as a function of $x$ for each time.

To obtain the results, 
first one has to set the parameter in `par_ini.d` 
indicated by *maximum time to evolve* to 1.0, and run the simulation.  
Then, to obtain the same plot, the output file `out_xkl.dat` must be used. 
As the default, 5 data blocks are generated. 
The 4th and 5th data blocks are the same one. 
The four independent blocks correspond to the data sets at $t=0.25L$ (initial time), $t=0.50L+\delta t$
, $t=0.75L+\delta t$ and $t=1.00L+\delta t$ with $\delta t=0.00058431L$, respectively. 
The values of $x[L]$ and $K[1/L]$ on the $x$-axis are given in the first and 22nd columns, respectively. 
Therefore plotting the value of $\kappa=-(K(t,x)+3H(t))/(3H(t))$ as a function of $x$ for each block, 
one can obtain the same plot as Figure 1, where $H(t)=1/(2t)$. 

---

## Appendix

### A. Cosmological conformal 3+1 decomposition
<a id="sec-ccdec"></a>

We refer to [1](#ref-Harada-2015yda) for this section.
Following Ref. [2](#ref-Shibata-1999zs), we decompose the spatial metric and the extrinsic curvature $K_{ij}$ as follows:

$$
\begin{align}
    \gamma_{ij}&=\psi^4a(t)^2\tilde\gamma_{ij} \\
    K_{ij}&=\psi^4a^2\tilde A_{ij}+\frac{\gamma_{ij}}{3}K, \quad \text{(A2)}
\end{align}
$$

<a id="eq-decK"></a>

where $a(t)$ is the scale factor of the background homogeneous and isotropic universe, $K$ is the trace of the extrinsic curvature, and we choose $\tilde\gamma_{ij}$ such that ${\rm det}(\tilde \gamma_{ij})$ is time independent and equal to ${\rm det}(f_{ij})$ with $f_{ij}$ being flat metric components. 
Hereafter, we raise and lower the indices of an object with tilde by using $\tilde \gamma_{ij}$ and its inverse $\tilde \gamma^{ij}$. 
From Eq. (A2), we find $\tilde\gamma^{ij}\tilde A_{ij}=0$. 
We define three covariant derivatives $D_i$, $\tilde D_i$ and $\mathcal D_i$ as the covariant derivatives associated with $\gamma_{ij}$, $\tilde\gamma_{ij}$ and $f_{ij}$, respectively. 

From the definition of the extrinsic curvature, we obtain

$$
\begin{align}
    (\partial_t-\mathcal L_\beta)\psi&=-\frac{\dot a}{2a}\psi+\frac{\psi}{6}\left(-\alpha K+\mathcal D_k\beta^k\right), \quad \text{(A3)} \\
    (\partial_t-\mathcal L_\beta)\tilde \gamma_{ij}&=-2\alpha \tilde A_{ij}-\frac{2}{3}\tilde \gamma_{ij} \mathcal D_k \beta^k. \quad \text{(A4)}
\end{align}
$$

<a id="eq-psievo"></a><a id="eq-gammaevo"></a>

The Hamiltonian and momentum constraints are given by 

$$
\begin{align}
    \tilde\triangle\psi&=\frac{\tilde R^i_i}{8}\psi-2\pi\psi^5a^2E-\frac{\psi^5a^2}{8}\left(\tilde A_{ij}\tilde A^{ij}-\frac{2}{3}K^2+2\Lambda\right), \quad \text{(A5)} \\
    \tilde D^j(\psi^6 \tilde A_{ij})-\frac{2}{3}\psi^6\tilde D_i K&=8\pi p_i \psi^6, \quad \text{(A6)}
\end{align}
$$

<a id="eq-hamcon"></a><a id="eq-momcon"></a>

where $\tilde R_{ij}$ is the Ricci curvature tensor with respect to the metric $\tilde \gamma_{ij}$. 
The evolution equations are written as 

$$
\begin{align}
    (\partial_t-\mathcal L_\beta)\tilde A_{ij}&=\frac{1}{a^2\psi^4}\left[\alpha\left(R_{ij}-\frac{8\pi}{a^2\psi^4}S_{ij}\right)-D_iD_j\alpha\right]_{\rm TL} \nonumber \\
    &\quad +\alpha\left(K\tilde A_{ij}-2\tilde A_{ik}\tilde A^k_j\right)-\frac{2}{3}\tilde A_{ij}\mathcal D_k\beta^k, \quad \text{(A7)} \\
    (\partial_t-\mathcal L_\beta)K&=\alpha\left(\tilde A_{ij}\tilde A^{ij}+\frac{1}{3}K^2-\Lambda\right)-D_kD^k\alpha+4\pi\alpha(E+S^k_k), \quad \text{(A8)}
\end{align}
$$

<a id="eq-Aevo"></a><a id="eq-Kevo"></a>

where $R_{ij}$ is the Ricci curvature tensor with respect to the metric $\gamma_{ij}$, TL denotes the trace-less part of the object, and $\mathcal L_\beta$ is the Lie derivative along $\beta^i$. 

The hydrodynamical equations are written in the form

$$
\begin{align}
&\left[\psi^{6}a^{3}\left((\rho+P)\Gamma^{2}-P\right)\right]_{,t}
+\frac{1}{\sqrt{f}}\left[\sqrt{f}
\psi^{6}a^{3}\left((\rho+P)\Gamma^{2}-P\right)V^{l}\right]_{,l}
\nonumber \\
&=-\frac{1}{\sqrt{f}}\left[\sqrt{f}\psi^{6}a^{3}P(V^{l}+\beta^{l})\right]_{,l}
+\alpha\psi^{6}a^{3}PK
-\alpha^{-1}\alpha_{,l}\psi^{6}a^{3}\Gamma^{2}(\rho+P)(V^{l}+\beta^{l})
\nonumber \\
&\quad
 +\alpha^{-1}\psi^{10}a^{5}\Gamma^{2}(\rho+P)(V^{l}+\beta^{l})(V^{m}+\beta^{m})\left(\tilde{A}_{lm}+\frac{\tilde{\gamma}_{lm}}{3}K\right), \quad \text{(A9)} \\
&(\Gamma\psi^{6}a^{3}(\rho+P)u_{j})_{,t}+\frac{1}{\sqrt{f}}(\sqrt{f}
\Gamma\psi^{6}a^{3}(\rho+P)V^{k}u_{j})_{,k} \nonumber \\
&=-\alpha\psi^{6}a^{3}P_{,j}+\Gamma\psi^{6}a^{3}(\rho+P)
\left(-\Gamma\alpha_{,j}+u_{k}\beta^{k}_{,j}-\frac{u_{k}u_{l}}{2u^{t}}\gamma^{kl}_{,j}\right). \quad \text{(A10)}
\end{align}
$$

<a id="eq-Hyd_ene"></a><a id="eq-Hyd_mom"></a>

### B. Linear perturbation equations
<a id="sec-linear"></a>

For simplicity, we focus on the case  $P=w\rho$ hereafter. 
In this section, we consider the linear perturbation on 
a background homogeneous and isotropic spatially flat spacetime. 
We denote the small parameter with respect to the perturbation amplitude as $\epsilon$. 
Then, the order of each variable introduced in Sec. A is given as follows:

$$
\psi=1+\mathcal O(\epsilon),~\gamma_{ij}=f_{ij}+\mathcal O(\epsilon),
~K=-3H+ O(\epsilon),~\tilde A_{ij}= O(\epsilon),~
\rho=\rho_{\rm b}+ O(\epsilon),  
$$

where $H$ is the background Hubble expansion rate and $\rho_{\rm b}=3H^2/(8\pi)$. 

We introduce the following perturbation variables of $\mathcal O(\epsilon)$:

$$
\begin{align}
\xi&:=\psi-1, \\
\chi&:=\alpha-1, \\
\kappa&:=-\frac{K+3H}{3H}, \\
\delta&:=\frac{\rho-\rho_{\rm b}}{\rho_{\rm b}}, \\
h_{ij}&:=\tilde \gamma_{ij}-f_{ij}. 
\end{align}
$$

Since we are interested in the scalar perturbation, introducing the two scalar variables $h$ and $A$, we assume that $h_{ij}$ and $\tilde A_{ij}$ are respectively given as 

$$
\begin{align}
h_{ij}&=\left(\mathcal D_i\mathcal D_j -\frac{1}{3}f_{ij}\triangle\right)h, \\
\tilde A_{ij}&=\left(\mathcal D_i\mathcal D_j -\frac{1}{3}f_{ij}\triangle\right)A. 
\end{align}
$$

Then, in the linear order, EoM can be written as follows:

$$
\begin{align}
\triangle \xi&=\frac{1}{12}\triangle\triangle h -\frac{3}{4}a^2(H^2-3\Lambda)\delta+\frac{3}{2}a^2H^2\kappa, \\
\triangle A&=-3H\kappa+\frac{3}{2}(3H^2-\Lambda)(1+w)(v+\beta), \\
\partial_t A&=\frac{1}{a^2}\left(-2\xi+\frac{1}{6}\triangle h -\chi\right)-3HA, \\
\partial_t \xi&=\frac{1}{2}H(\chi+\kappa)+\frac{1}{6a^2}\triangle \beta, \\
\partial_t \kappa&=-\frac{1}{2}(1+w)\left(3H-\frac{\Lambda}{H}\right)\chi+\frac{1}{3a^2H}\triangle \chi \nonumber \\
			&\quad -\frac{1}{2}\left[(1-3w)H+(1+w)\frac{\Lambda}{H}\right]\kappa 
			-\frac{1}{6}(1+3w)\left(3H-\frac{\Lambda}{H}\right)\delta, \\
\partial_t h&=-2A+\frac{2}{a^2}\beta, \\
6\partial_t\xi+\partial_t \delta&=-(1+w)\frac{1}{a^2}\triangle v-w\frac{1}{a^2}\triangle \beta -3wH(\chi+\kappa), \\
\partial_t v+\partial_t \beta&=3wH(v+\beta)-\frac{w}{1+w}\delta-\chi. 
\end{align}
$$


A useful set of gauge invariant variables is given by 

$$
\begin{align}
\Psi&:=2\xi+H\left(\beta-\frac{1}{2}a^2\partial_th\right)-\frac{1}{6}\triangle h, \quad \text{(B17)} \\
\Phi&:=\chi+\partial_t \left(\beta-\frac{1}{2}a^2\partial_t h\right), \quad \text{(B18)} \\
\Delta&:=\delta-3(1+w)H(\beta+v), \quad \text{(B19)} \\
V&:=\frac{v}{a}+\frac{1}{2}a\partial_t h, \quad \text{(B20)} \\
\mathcal K&:=\kappa-\left[\frac{1}{2}(1+w)\left(3H-\frac{\Lambda}{H}\right)-\frac{1}{3a^2H}\triangle\right]\left(\beta-\frac{1}{2}a^2\partial_th\right), \quad \text{(B21)} \\
\Xi&:=A-\frac{1}{a^2}\left(\beta-\frac{1}{2}a^2\partial_t h\right). \quad \text{(B22)}
\end{align}
$$

<a id="eq-Psixi"></a><a id="eq-Phichi"></a><a id="eq-Deldel"></a><a id="eq-Vv"></a><a id="eq-Kap"></a><a id="eq-XiA"></a>

EoM can be reduced to the following equations:

$$
\begin{align}
0&=a\partial_t\left(a\partial_t\Phi\right)+3(1+w)a^2H\partial_t\Phi -w \triangle\Phi +(1+w)a^2\Lambda \Phi, \quad \text{(B23)} \\
\Psi&=-\Phi, \quad \text{(B24)} \\
\Delta&=\frac{2}{a^2(3H^2-\Lambda)}\triangle \Phi, \quad \text{(B25)} \\
\mathcal K&=-\frac{1}{aH}\partial_t(a\Phi), \quad \text{(B26)} \\
V&=-\frac{2}{(1+w)a^2(3H^2-\Lambda)}\partial_t(a\Phi), \quad \text{(B27)} \\
\Xi&=0. 
\end{align}
$$

<a id="eq-forPhi"></a><a id="eq-Psi"></a><a id="eq-Delta"></a><a id="eq-K"></a><a id="eq-V"></a>

Therefore, a linear solution is described by a solution of Eq. (B23). 

### C. Solution of the perturbation equations with the synchronous gauge
<a id="sec-sols_synchronous"></a>

In the synchronous gauge given by $\alpha=\beta^i=0$, for the single mode perturbation in the radiation-dominated universe, the master equation (B23) can be rewritten as 

$$
    \frac{3}{H^2}\partial_t^2\Phi+\frac{15}{H}\partial_t\Phi+\frac{k^2}{a^2H^2}\Phi=0. 
$$

The growing mode solution is given by Eq. (1) with 

$$
    f(t)=-\frac{1}{a}j_1\left(\frac{k}{\sqrt{3}aH}\right), 
$$

where $j_1$ is the spherical Bessel function of the first kind. 
Then the gauge invariant variables $\Psi$, $\Delta$, $\mathcal K$ and $V$ can be
explicitly written through $\Phi$ by using Eqs. (B24), (B25), (B26), (B27). 
Since $\chi=\beta=0$ in the synchronous gauge, from Eq. (B18), we obtain

$$
    \frac{h(t,\vec x)}{\mathcal A g(\vec x)}=-2\int_0^t {\rm d} t'\frac{1}{a^2(t')}\int^{t'}_0{\rm d} t''f(t''). 
$$

This integration can be numerically performed. 
Then, by using the numerical solution of $h(t,\vec x)$, we obtain the perturbation variables $\xi$, $\kappa$, $A$, $\delta$ and $v$ through 
Eqs. (B17), (B19), (B20), (B21), (B22). 
Specifically, for $H_{\rm i}=2/L$ and $t=t_{\rm i}:=1/(2H_{\rm i})$, we obtain the values of the geometrical variables as follows:

$$
\begin{align}
    \frac{h(t_{\rm i},\vec x)}{\mathcal A g(\vec x)}&=0.0370205697380725 L^2, \\
    \frac{\kappa(t_{\rm i},\vec x)}{\mathcal A g(\vec x)}&=-0.178126451216426, \\
    \frac{\xi(t_{\rm i},\vec x)}{\mathcal A g(\vec x)}&=0.181157064844222, \\
    \frac{v(t_{\rm i},\vec x)}{\mathcal A g(\vec x)}&=-0.01470597764359731 L, \\
    \frac{A(t_{\rm i},\vec x)}{\mathcal A g(\vec x)}&=-0.0725272477763359 L^2.  
\end{align}
$$


### D. Other useful gauge invariant variables
<a id="sec-other_gauge_var"></a>

Another useful set of gauge invariant variables is given by replacing $\mathcal K$ and $\Xi$ by 
$\widetilde{\mathcal K}$ and $\widetilde\Xi$ defined as 

$$
\begin{align}
\widetilde{\mathcal K}&:=\kappa-\left[\frac{1}{2}(1+w)\left(3H-\frac{\Lambda}{H}\right)-\frac{1}{3a^2H}\triangle\right]\left(\beta+v\right), \\
\widetilde \Xi&:=A-\frac{1}{a^2}\left(\beta+v\right). 
\end{align}
$$

By definition, these varables are equivalent to the perturbation of the trace and 
the traceless part of the extrinsic curvature in the comoving gauge $v+\beta=0$ 
or equivalently $u^\mu=n^\mu$. 
Therefore, these two variables correspond to the expansion and shear of the fluid four velocity. 
From EoM, we obtain 

$$
\begin{align}
\widetilde{\mathcal K}&=-\frac{2}{3}\frac{\partial_t(a\triangle\Phi)}{(1+w)a^3H\left(3H^2-\Lambda\right)}, \\
\widetilde \Xi&=2\frac{\partial_t(a\Phi)}{(1+w)a^3\left(3H^2-\Lambda\right)}. 
\end{align}
$$


Yet another useful vriable is $\widetilde\Psi$ defined as follows:

$$
\widetilde \Psi:=2\xi+H(\beta+v)-\frac{1}{6}\triangle h. 
$$

In the comoving gauge, we obtain 

$$
\widetilde \Psi=-\frac{1}{4}a^2R, 
$$

where $R$ is the Ricci scalar with respect to the 3-metric $\gamma_{ij}$. 
It can be shown that $\partial_t\widetilde \Psi=0$ for $w=0$. 

### References

<a id="ref-Harada-2015yda"></a>[1]: 
T. Harada, C.-M. Yoo, T. Nakama, and Y. Koga, Phys. Rev. **D91**, 084057 (2015), Cosmological long-wavelength solutions and primodial black hole formation.

<a id="ref-Shibata-1999zs"></a>[2]: 
M. Shibata and M. Sasaki, Phys. Rev. **D60**, 084002 (1999), Black hole formation in the Friedmann universe: Formulation and computation in numerical relativity.

