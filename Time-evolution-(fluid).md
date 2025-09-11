## Time evolution for fluid

The notation is complicatedly mixed from
Refs. [\[1-3\]](#ref-1).
The relation is written as much as possible.

### Fluid quantities and dynamical eqs in 3+1 form

We consider the perfect fluid whose energy-momentum tensor is given by

$$ T\_{\mu\nu}=(\rho + P)u\_\mu u\_\nu +P g\_{\mu\nu}, $$

where $ u^\mu $ is the
fluid four-velocity and the Lorentz factor $\Gamma$ is given by [\[f1\]](#footnote-1)
$\Gamma=-u^\mu n_\mu$
with $n_\mu$ being the normal one-form for the
time slice. We also introduce the velocity relative to the Eulerian
observer $U^\mu$ as [\[f2\]](#footnote-2) 

$$ u^\mu =\Gamma ( n^\mu+U^\mu ) $$

with
$n^\mu U_\mu=0$ 
<a id="eq-gam"></a> 
and

$$ \begin{eqnarray}
\Gamma=\left(1-U^iU_i\right)^{-1/2}. \quad (1)
\end{eqnarray} $$


The fluid energy density measured by the Eulerian
observer is given <a id="eq-egam"></a> by 

$$E=T^{\mu\nu}n_\mu n_\nu=\Gamma^2(\rho+P)-P.  \quad (2)$$

Let us write the proper rest mass energy density as
$\rho_0$. Then, the relativistic specific enthalpy is defined by [\[f3\]](#footnote-3) 

$$h=\frac{\rho+P}{\rho_0}=\frac{\rho_0(1+\varepsilon)+P}{\rho_0}.$$

where $\rho_0\varepsilon$ is
the internal energy. Let $D$ denote the baryon rest mass density
measured by the Eulerian observer as [\[f4\]](#footnote-4) 

$$D=\rho_0\Gamma.$$

For later convenience, we also introduce the fluid
momentum density measured by the Eulerian observer $p_\mu$ 
<a id="eq-pmu"></a> as

$$p_\mu=(E+P)U_\mu.  \quad (3)$$

Then, the fluid equations are written
as [\[1\]](#ref-1)

$$\begin{aligned}
\left(\partial_t-\mathcal L_\beta\right)D+&D_i(\alpha D U^i)-\alpha K D=0,  \\
\left(\partial_t-\mathcal L_\beta\right)E+&\alpha\left[D_ip^i-(E+P)(K+K_{ij}U^iU^j)\right]
+p^iD_i\alpha=0,  \\
\left(\partial_t-\mathcal L_\beta\right)p_i+&
\alpha D_j(P\delta^j_i+p_iU^j)+\left[P\delta^j_i+p_iU^j\right]
D_j\alpha
-\alpha K p_i+ED_i\alpha=0. \end{aligned}$$

These equations can be
rewritten as 

$$\begin{aligned}
\partial_t(\sqrt{\gamma}D)+&\partial_i\left[\alpha\sqrt{\gamma}D\left(U^i-\frac{\beta^i}{\alpha}\right)\right]=0,  \\
\partial_t(\sqrt{\gamma}E)+&\partial_i\left[\alpha\sqrt{\gamma}\left(p^i-\frac{\beta^i}{\alpha}E\right)\right]
+\sqrt{\gamma}\left(p^i\partial_i\alpha-\alpha S_{ij}K^{ij}\right)=0, \\
\partial_t(\sqrt{\gamma}p_i)+&\partial_j \left[\alpha\sqrt{\gamma}\left\\{p_i\left(U^j-\frac{\beta^j}{\alpha}\right)+\delta^j_iP\right\\}\right]\cr
&+\sqrt{\gamma}\left(E\partial_i\alpha-p_j\partial_i\beta^j+\frac{1}{2}\alpha S_{jk}\partial_i\gamma^{jk}\right)=0, \end{aligned}$$
where $$S_{ij}=(E+P)U_iU_j+P\gamma_{ij}.$$

Let us define the following
variables: 

$$\begin{aligned}
\rho_\* =&\sqrt{\gamma}D,\\
S_0 =&\sqrt{\gamma}E,\\
S_i =&\sqrt{\gamma}p_i. \end{aligned}$$

Then, the equations can be
rewritten <a id="eq-continuity"></a> <a id="eq-energycons"></a> <a id="eq-euler"></a> as 

$$\begin{eqnarray}
\partial_t\rho\_\* &+&\partial_i\left[\rho\_\*V^i\right]=0, \quad (4)\\
\partial_tS\_0 &+&\partial\_i\left[S\_0V^i+P\sqrt{\gamma}(V^i+\beta^i)\right]
+S^iD\_i\alpha-\alpha \sqrt{\gamma}S\_{ij}K^{ij}=0,  
 \quad (5)\\
\partial\_tS_i &+&\partial_j \left[S\_iV^j+\alpha\sqrt{\gamma}\delta^j\_iP\right]+S\_0D\_i\alpha-S\_j\partial\_i\beta^j+\frac{1}{2}\alpha \sqrt{\gamma}S\_{jk}\partial\_i\gamma^{jk}=0,  \quad (6)
\end{eqnarray}$$

where we have introduced $V^i$ as
$V^i=\alpha U^i-\beta^i,$
and used the following relations
$\alpha p^i-E\beta^i=EV^i+P(V^i+\beta^i).$

Note that $V^i=u^i/u^0$.
[\[f5\]](#footnote-5) We solve the above equations for the dynamical variables $\rho_*$,
$S\_0$ and $S\_i$. The so-called primitive variables are $\rho$, $V^i$ and
$\varepsilon$. The fluxes are given by 

$$\begin{aligned}
f_{\rho_*}^i =&\rho_*V^i, \\
f_{S_0}^i =&S_0V^i+\sqrt{\gamma}P(V^i+\beta^i), \\
f_{S_j}^i =&S_jV^i+\alpha\sqrt{\gamma}\delta^i_jP. \end{aligned}$$

We note that the variable $\gamma$ in the fluxes can be evaluated by
$\gamma={\rm e}^{12\psi}\tilde \gamma
={\rm e}^{12\psi}f$ with $f$ being the determinant of the reference flat metric.

From the Jacobi matrix of the fluxes, we obtain the following expression
for the three characteristic speeds for three directions:

$$\begin{aligned}
\lambda_0^i =&V^i,\\
\lambda_\pm^i =&
\frac{\alpha}{1-U^2c_{\rm s}^2}\left\\{U^i(1-c_{\rm s}^2)
\pm c_{\rm s}\sqrt{(1-U^2)\left[\gamma^{ii}(1-U^2c_{\rm s}^2)-(1-c_{\rm s}^2)U^iU^i\right]}\right\\}, \end{aligned}$$

where $c_{\rm s}$ is the sound velocity defined by

$$c_{\rm s}^2=\left(\frac{\partial P}{\partial\rho}\right)_s$$

with fixed specific entropy $s$.

### Primitive variables from dynamical variables

The equations between the primitive variables and the conserved
variables are given <a id="eq-ptod4"></a> by 

$$\begin{eqnarray}
P &=&P(\rho,\varepsilon), \\
\rho_\* &=&\sqrt{\gamma}\Gamma\frac{\rho}{1+\varepsilon}, \\
S_0 &=&\sqrt{\gamma}\left[\Gamma^2(\rho+P)-P\right], \\
S_i &=&\sqrt{\gamma}\left(E+P\right)U_i
=\frac{1}{\alpha}\left(S_0+\sqrt{\gamma}P\right)\gamma_{ij}\left(V^j+\beta^j\right).  \quad (7)
\end{eqnarray}$$

We need to invert these equations to
obtain the primitive variables from the dynamical variables.

From Eqs. [(1)](#eq-gam) and [(3)](#eq-pmu), we <a id="eq-gam2p2"></a> obtain 

$$\Gamma^2p^2=(E+P)^2(\Gamma^2-1),  \quad (8)$$

where $p^2=p^\mu p_\mu$. From Eq. [(2)](#eq-egam), 
we <a id="eq-gam2"></a> find 

$$\Gamma^2=\frac{E+P}{\rho+P}.  \quad (9)$$

Substituting Eq. [(9)](#eq-gam2) into Eq. [(8)](#eq-gam2p2), 
we <a id="eq-prho"></a> obtain 

$$p^2-E^2-(P-\rho)E+\rho P=0.  \quad (10)$$

### Barotropic EoM

Let us assume $P=P(\rho)$. In this case, we need not solve the
continuity equation
[(4)](#eq-continuity) unless we are interested in the value of the
internal energy. Since the values of $E$ and $p_i$ can be calculated
from the dynamical variables $S_0$ and $S_i$,
Eq. [(10)](#eq-prho)
can be regarded as an equation to get the value of $\rho$ with a given
equation of state $P=P(\rho)$. Once the value of $\rho$ is calculated,
the value of $\Gamma$ is given by
Eq. [(9)](#eq-gam2).
From Eq. [(7)](#eq-ptod4), the value of $V^i$ is given by

$$V^i=\alpha U^i-\beta^i=\alpha\frac{\gamma^{ij}S_j}{S_0+\sqrt{\gamma}P}-\beta^i.$$

The value of $\varepsilon$ is given <a id="eq-varep"></a> by

$$\varepsilon=\frac{\rho-\rho_0}{\rho_0}=\frac{\sqrt{\gamma}\Gamma\rho-\rho_\*}{\rho_\*}.  \quad (11)$$

For the case $P=w\rho$, we obtain

$$\rho=\frac{1}{2w}\left[-(1-w)E+\sqrt{E^2(1-w)^2+4w(E^2-p^2)}\right].$$

From Eq. [(9)](#eq-gam2), the value of $\Gamma$ is given by

$$\Gamma^2=\frac{E+w\rho}{(1+w)\rho}.$$

From the conservation equation
$u^\mu\nabla_\nu T_\mu^\nu=0$ and the continuity equation
$\nabla_\mu(\rho_0 u^\mu)=0$, we obtain

$$\mathrm{d}\ln(1+\varepsilon)=w\mathrm{d}\ln\rho_0.$$

Then, the value
of $\varepsilon$ is given by 

$$\varepsilon=C\rho_0^w-1,$$

or, <a id="eq-vareps"></a> equivalently, 

$$\varepsilon=\varepsilon_\rho:=C'\rho^{w/(1+w)}-1,  \quad (12)$$

where $C$ and $C'$ are integration constants fixed
by the initial condition. If we solve
Eq. [(4)](#eq-continuity), the value of $\varepsilon$ calculated by
Eq. [(11)](#eq-varep) should be consistent with
Eq. [(12)](#eq-vareps).

### Flux calculation scheme

For the flux calculation, we use a central scheme with MUSCL (Mono
Upstream-centered Scheme for Conserva-tion
Laws) [\[4\]](#ref-4) [\[5\]](#ref-5).

For simplicity, let us consider the following 1-dimensional equation in
a conserved form: 

$$\partial_t u +\partial_x f(u)=0.$$

We evaluate the
flux in a finite difference formula through the values at mid-points
between two grid points as follows:

$$\partial_t u=-\frac{1}{\Delta x}\left(f_{i+1/2}-f_{i-1/2}\right). $$

In order to evaluate $f_{i\pm1/2}$, we first introduce the following
variables for the value of $u$ at the point specified by $i+1/2$:

$$\begin{aligned}
(u\_L)\_{i+1/2} =&u\_i+\frac{1}{4}\left((1-\kappa)(\bar \Delta\_-)\_i+(1+\kappa)(\bar \Delta\_+)\_i\right),\\
(u\_R)\_{i+1/2} =&u\_{i+1}-\frac{1}{4}\left((1-\kappa)(\bar{\Delta}\_+)\_{i+1}+(1+\kappa)(\bar{\Delta}\_-)\_{i+1}\right), \end{aligned}$$

where $\kappa$ is a parameter to specify
the way to the interpolation, and $(\bar \Delta\_\pm)\_i$ is defined by

$$\begin{aligned}
(\bar \Delta\_+)\_i =&{\rm minmod}((\Delta\_+)\_i,b(\Delta\_-)\_i),\\
(\bar \Delta\_-)\_i =&{\rm minmod}((\Delta\_-)\_i,b(\Delta\_+)\_i)\end{aligned}$$

with 

$$\begin{aligned}
(\Delta\_+)\_i =&u\_{i+1}-u\_i,\\
(\Delta\_-)\_i =&u\_i-u\_{i-1}.\end{aligned}$$

The function minmod($a$,$b$)
returns 0 if $a$ and $b$ have different signs, and if not, the value of
one of the arguments which has a smaller absolute value. That is,

$${\rm minmod}(a,b)={\rm sign}(a){\rm max}(0,{\rm min}(|a|,{\rm sign}(a) b)).$$

Then, the flux is evaluated as

$$f=\frac{1}{2}\left(f(u\_L)+f(u\_R)-a^\*(u\_R-u\_L)\right),$$

where $a^\*$ is
the value of the fastest characteristic speed given by

$$a^\*={\rm max}\{|\lambda\_{0L}|,|\lambda\_{+L}|,|\lambda\_{-L}|,|\lambda\_{0R}|,|\lambda\_{+R}|,|\lambda\_{-R}|\}.$$


<a id="ref-1"></a>[1]: 
E. Gourgoulhon, 3+1 formalism in general relativity: bases of numerical relativity(Springer, Berlin New York, 2012)

<a id="ref-2"></a>[2]:
J. A. Font, Living Rev. Rel. **11**, 7 (2008), Numerical Hydrodynamics and Magnetohydrodynamics in General Relativity.

<a id="ref-3"></a>[3]:
M. Shibata, Numerical Relativity (World Scientific Publishing Co. Pte. Ltd, Singapore, 2016)

<a id="ref-4"></a>[4]:
A. Kurganov and E. Tadmor, Journal of Computational Physics **160**, 241 (2000), New High-Resolution Central Schemes for Nonlinear Conservation Laws and Convection-Diffusion Equations.

<a id="ref-5"></a>[5]:
M. Shibata and J. A. Font, Phys. Rev. **D72**, 047501 (2005), Robustness of a high-resolution central scheme for hydrodynamic simulations in full general relativity.

<a id="ref-6"></a>[6]:
T. Harada, C.-M. Yoo, T. Nakama, and Y. Koga, Phys. Rev. **D91**, 084057 (2015), Cosmological long-wavelength solutions and primodial black hole formation.

<a id="ref-7"></a>[7]:
M. Shibata and M. Sasaki, Phys. Rev. **D60**, 084002 (1999), Black hole formation in the Friedmann universe: Formulation and computation in numerical relativity.


<a id="footnote-1"></a>[f1]: 
$\Gamma$ is $W$ in Font [\[2\]](#ref-2) and $w$ in Shibata [\[3\]](#ref-3).

<a id="footnote-2"></a>[f2]:
$U^i$ is $v^i$ in Font [\[2\]](#ref-2).

<a id="footnote-3"></a>[f3]:
$\rho\_0$ is $\rho$ in Shibata [\[3\]](#ref-3).

<a id="footnote-4"></a>[f4]:
$D$ is $m\_{\rm B}\mathcal  N\_{\rm B}$ in [\[1\]](#ref-1).

<a id="footnote-5"></a>[f5]:
$V^i$ is $v^i$ in Shibata [\[3\]](#ref-3).
