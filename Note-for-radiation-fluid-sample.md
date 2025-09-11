## Note for the time evolution sample for radiation fluid

<!--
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

-->

### Consistency check 

<a id="sec-ccdec"></a>

<!--
We solve the hydro-dynamic
equations [(4)](#eq-continuity),
[(5)](#eq-energycons) and
[(6)](#eq-euler)
by a central scheme briefly explained in the previous section. 
-->

As a
first check, let us compare our non-linear calculation with a linear
perturbation solution. The linear perturbation equations and useful
gauge invariant variables are summarized in Appendix. For simplicity, we
consider the following single-mode <a id="eq-phisol"></a> perturbation:

$$\Phi(t,\mathbf{x})=\mathcal A f(t)g(\mathbf{x})=\mathcal A f(t) \sum\_{i=1}^3 \cos(k x\_i),  \quad (13)$$

where each component $x\_i$ denotes the spatial
coordinates $x$, $y$ and $z$, and $f(t)$ gives the growing mode solution
of the master equation
[(23)](#eq-forphi).  In the following calculation, we set $w=1/3$,
$k=\pi/L$, $H\_{\rm i}=2/L$ and $\mathcal A=0.01$, where $H\_{\rm i}$ and
$L$ are the initial Hubble parameter and the size of the numerical box.
The initial scale factor is set to be 1. The calculation is performed in
the domain $-L\leq x\leq L$, $0\leq y\leq L$ and $0\leq z\leq L$ The
coordinate length $L$ is covered by 36 grid points with grids on both
ends. The gauge is fixed by $\alpha=\beta^i=0$ for convenience in
comparison with linear perturbation. We note that the initial
configurations of the fluid dynamical variables are set so that the
constraint equations [(15)](#eq-hamcon) and
[(16)](#eq-momcon) are satisfied. That is, we need not solve the
constraint equations but calculate the value of $S\_0=\sqrt{\gamma}E$ and
$S\_i=\sqrt{\gamma}p\_i$ from the geometrical variables through constraint
equations [(15)](#eq-hamcon) and
[(16)](#eq-momcon).

Let us compare our result with that given by the linearized equations.
In Fig. [1](#fig-kap), we show
the value of $\kappa$ defined by 

$$\kappa=-\frac{K+3H}{3H}.$$

The deviation between the numerical solution and the linearized solution can
be regarded as the effect of the non-linearity.

<a id="fig-kap"></a>

![The value of $\kappa$ on $x$ axis is depicted as a function of $x$ for each time. ](images/kap.png)

Figure 1: The value of $\kappa$ on $x$ axis is depicted as a function of $x$ for each time.


To obtain the results, first one has to set the parameter in `par_ini.d`
indicated by *maximum time to evolve* to 1.0, and run the simulation.
Then, to obtain the same plot, the output file `out_xkl.dat` must be
used. As the default, 5 data blocks are generated. The 4th and 5th data
blocks are the same one. The four independent blocks correspond to the
data sets at $t=0.25L$ (initial time), $t=0.50L+\delta t$ ,
$t=0.75L+\delta t$ and $t=1.00L+\delta t$ with $\delta t=0.00058431L$,
respectively. The values of $x[L]$ and $K[1/L]$ on the $x$-axis are
given in the first and 22nd columns, respectively. Therefore plotting
the value of $\kappa=-(K(t,x)+3H(t))/(3H(t))$ as a function of $x$ for
each block, one can obtain the same plot as
Fig. [1](#fig-kap), where $H(t)=1/(2t)$.

### Cosmological conformal 3+1 decomposition

We refer to [\[6\]](#ref-6) for this section. Following
Ref. [\[7\]](#ref-7), we decompose the spatial metric and the extrinsic
curvature $K\_{ij}$ as <a id="eq-deck"></a> follows: 

$$\begin{aligned}
\gamma\_{ij} =&\psi^4a(t)^2\tilde\gamma\_{ij}\\
K\_{ij} =&\psi^4a^2\tilde A\_{ij}+\frac{\gamma\_{ij}}{3}K, \quad (14)
\end{aligned}$$

where $a(t)$ is the scale factor of
the background homogeneous and isotropic universe, $K$ is the trace of
the extrinsic curvature, and we choose $\tilde\gamma\_{ij}$ such that
${\rm det}(\tilde \gamma\_{ij})$ is time independent and equal to
${\rm det}(f\_{ij})$ with $f\_{ij}$ being flat metric components.
Hereafter, we raise and lower the indices of an object with tilde by
using $\tilde \gamma\_{ij}$ and its inverse $\tilde \gamma^{ij}$. From
Eq. ([(14)](#eq-deck)),
we find $\tilde\gamma^{ij}\tilde A\_{ij}=0$. We define three covariant
derivatives $D\_i$, $\tilde D\_i$ and $\mathcal D\_i$ as the covariant
derivatives associated with $\gamma\_{ij}$, $\tilde\gamma\_{ij}$ and
$f\_{ij}$, respectively.

From the definition of the extrinsic curvature, we obtain

$$\begin{aligned}
(\partial\_t-\mathcal L\_\beta)\psi =&-\frac{\dot a}{2a}\psi+\frac{\psi}{6}\left(-\alpha K+\mathcal D\_k\beta^k\right),\\
(\partial\_t-\mathcal L\_\beta)\tilde \gamma\_{ij} =&-2\alpha \tilde A\_{ij}-\frac{2}{3}\tilde \gamma\_{ij} \mathcal D\_k \beta^k. 
\end{aligned}$$

The Hamiltonian and momentum
constraints are given <a id="eq-hamcon"></a> <a id="eq-momcon"></a> by 

$$\begin{eqnarray}
&&\tilde\triangle\psi=\frac{\tilde R^i\_i}{8}\psi-2\pi\psi^5a^2E-\frac{\psi^5a^2}{8}\left(\tilde A\_{ij}\tilde A^{ij}-\frac{2}{3}K^2+2\Lambda\right), \quad (15)\\
&&\tilde D^j(\psi^6 \tilde A\_{ij})-\frac{2}{3}\psi^6\tilde D\_i K=8\pi p\_i \psi^6, \quad (16)
\end{eqnarray}$$

where $\tilde R\_{ij}$ is the Ricci
curvature tensor with respect to the metric $\tilde \gamma\_{ij}$. The
evolution equations are written as 

$$\begin{aligned}
    (\partial\_t-\mathcal L\_\beta)\tilde A\_{ij} =&\frac{1}{a^2\psi^4}\left[\alpha\left(R\_{ij}-\frac{8\pi}{a^2\psi^4}S\_{ij}\right)-D\_iD\_j\alpha\right]\_{\rm TL}\cr
    &+\alpha\left(K\tilde A\_{ij}-2\tilde A\_{ik}\tilde A^k\_j\right)-\frac{2}{3}\tilde A\_{ij}\mathcal D\_k\beta^k,\\
    (\partial\_t-\mathcal L\_\beta)K =&\alpha\left(\tilde A\_{ij}\tilde A^{ij}+\frac{1}{3}K^2-\Lambda\right)-D\_kD^k\alpha+4\pi\alpha(E+S^k\_k), 
\end{aligned}$$

where $R\_{ij}$ is the Ricci curvature
tensor with respect to the metric $\gamma\_{ij}$, TL denotes the
trace-less part of the object, and $\mathcal L\_\beta$ is the Lie
derivative along $\beta^i$.

The hydrodynamical equations are written in the form 

$$\begin{aligned}
&\left[\psi^{6}a^{3}\left\\{(\rho+P)\Gamma^{2}-P\right\\}\right]\_{,t}
+\frac{1}{\sqrt{f}}\left[\sqrt{f}
\psi^{6}a^{3}\left\\{(\rho+P)\Gamma^{2}-P\right\\}V^{l}\right]\_{,l}
\nonumber \\
 =&-\frac{1}{\sqrt{f}}\left[\sqrt{f}\psi^{6}a^{3}P(V^{l}+\beta^{l})\right]\_{,l}
+\alpha\psi^{6}a^{3}PK
-\alpha^{-1}\alpha\_{,l}\psi^{6}a^{3}\Gamma^{2}(\rho+P)(V^{l}+\beta^{l})
\nonumber \\
&
 +\alpha^{-1}\psi^{10}a^{5}\Gamma^{2}(\rho+P)(V^{l}+\beta^{l})(V^{m}+\beta^{m})\left(\tilde{A}\_{lm}+\frac{\tilde{\gamma}\_{lm}}{3}K\right), 
\\
&(\Gamma\psi^{6}a^{3}(\rho+P)u\_{j})\_{,t}+\frac{1}{\sqrt{f}}(\sqrt{f}
\Gamma\psi^{6}a^{3}(\rho+P)V^{k}u\_{j})\_{,k} \nonumber \\
=& -\alpha\psi^{6}a^{3}P\_{,j}+\Gamma\psi^{6}a^{3}(\rho+P)
\left(-\Gamma\alpha\_{,j}+u\_{k}\beta^{k}\_{,j}-\frac{u\_{k}u\_{l}}{2u^{t}}\gamma^{kl}\_{,j}\right). 
\end{aligned}$$

### Linear perturbation equations

For simplicity, we focus on the case $P=w\rho$ hereafter. In this
section, we consider the linear perturbation on a background homogeneous
and isotropic spatially flat spacetime. We denote the small parameter
with respect to the perturbation amplitude as $\epsilon$. Then, the
order of each variable introduced in
Sec. [5](#sec-ccdec) is given as follows:

$$\psi=1+\mathcal O(\epsilon),~\gamma\_{ij}=f\_{ij}+\mathcal O(\epsilon),
~K=-3H+ O(\epsilon),~\tilde A\_{ij}= O(\epsilon),~
\rho=\rho\_{\rm b}+ O(\epsilon),$$

where $H$ is the background Hubble
expansion rate and $\rho\_{\rm b}=3H^2/(8\pi)$.

We introduce the followig perturbation variables of
$\mathcal O(\epsilon)$: 

$$\begin{aligned}
\xi&:=&\psi-1, \\
\chi&:=&\alpha-1, \\
\kappa&:=&-\frac{K+3H}{3H}, \\
\delta&:=&\frac{\rho-\rho\_{\rm b}}{\rho\_{\rm b}}, \\
h\_{ij}&:=&\tilde \gamma\_{ij}-f\_{ij}. \end{aligned}$$

Since we are
interested in the scalar perturbation, introducing the two scalar
variables $h$ and $A$, we assume that $h\_{ij}$ and $\tilde A\_{ij}$ are
respectively given as 

$$\begin{aligned}
h\_{ij} =&\left(\mathcal D\_i\mathcal D\_j -\frac{1}{3}f\_{ij}\triangle\right)h, \\
\tilde A\_{ij} =&\left(\mathcal D\_i\mathcal D\_j -\frac{1}{3}f\_{ij}\triangle\right)A. \end{aligned}$$
Then, in the linear order, EoM can be written as follows:
$$\begin{aligned}
\triangle \xi =&\frac{1}{12}\triangle\triangle h -\frac{3}{4}a^2(H^2-3\Lambda)\delta+\frac{3}{2}a^2H^2\kappa, \\
\triangle A =&-3H\kappa+\frac{3}{2}(3H^2-\Lambda)(1+w)(v+\beta), \\
\partial\_t A =&\frac{1}{a^2}\left(-2\xi+\frac{1}{6}\triangle h -\chi\right)-3HA, \\
\partial\_t \xi =&\frac{1}{2}H(\chi+\kappa)+\frac{1}{6a^2}\triangle \beta, \\
\partial\_t \kappa =&-\frac{1}{2}(1+w)\left(3H-\frac{\Lambda}{H}\right)\chi+\frac{1}{3a^2H}\triangle \chi\cr
            &-\frac{1}{2}\left[(1-3w)H+(1+w)\frac{\Lambda}{H}\right]\kappa 
            -\frac{1}{6}(1+3w)\left(3H-\frac{\Lambda}{H}\right)\delta, \\
\partial\_t h =&-2A+\frac{2}{a^2}\beta, \\
6\partial\_t\xi+\partial\_t \delta =&-(1+w)\frac{1}{a^2}\triangle v-w\frac{1}{a^2}\triangle \beta -3wH(\chi+\kappa), \\
\partial\_t v+\partial\_t \beta =&3wH(v+\beta)-\frac{w}{1+w}\delta-\chi. \end{aligned}$$

A useful set of gauge invariant variables is 
given <a id="eq-psixi"></a> <a id="eq-phichi"></a> <a id="eq-deldel"></a>
<a id="eq-vv"></a> <a id="eq-kap"></a> <a id="eq-xia"></a>
by 

$$\begin{eqnarray}
\Psi&:=&2\xi+H\left(\beta-\frac{1}{2}a^2\partial\_th\right)-\frac{1}{6}\triangle h,  \quad (17)\\
\Phi&:=&\chi+\partial\_t \left(\beta-\frac{1}{2}a^2\partial\_t h\right), \quad (18)\\
\Delta&:=&\delta-3(1+w)H(\beta+v), \quad (19)\\
V&:=&\frac{v}{a}+\frac{1}{2}a\partial\_t h, \quad (20)\\
\mathcal K&:=&\kappa-\left[\frac{1}{2}(1+w)\left(3H-\frac{\Lambda}{H}\right)-\frac{1}{3a^2H}\triangle\right]\left(\beta-\frac{1}{2}a^2\partial\_th\right), \quad (21)
\\
\Xi&:=&A-\frac{1}{a^2}\left(\beta-\frac{1}{2}a^2\partial\_t h\right). \quad (22)
\end{eqnarray}$$

EoM can be reduced to the following
<a id="eq-forphi"></a>
<a id="eq-psi"></a>
<a id="eq-delta"></a>
<a id="eq-k"></a>
<a id="eq-v"></a>
equations: 

$$\begin{eqnarray}
0 =&a\partial\_t\left(a\partial\_t\Phi\right)+3(1+w)a^2H\partial\_t\Phi 
-w \triangle\Phi 
+(1+w)a^2\Lambda \Phi, \quad (23)\\
\Psi =&-\Phi, \quad (24)\\
\Delta =&\frac{2}{a^2(3H^2-\Lambda)}\triangle \Phi, \quad (25)\\
\mathcal K =&-\frac{1}{aH}\partial\_t(a\Phi), \quad (26)\\
V =&-\frac{2}{(1+w)a^2(3H^2-\Lambda)}\partial\_t(a\Phi), \quad (27)\\
\Xi =&0. 
\end{eqnarray}$$

Therefore, a linear solution is described by a
solution of Eq. [(23)](#eq-forphi).

### Solution of the perturbation equations with the synchronous gauge

In the synchronous gauge given by $\alpha=\beta^i=0$, for the single
mode perturbation in the radiation-dominated universe, the master
equation [(23)](#eq-forphi) can be rewritten as

$$\frac{3}{H^2}\partial\_t^2\Phi+\frac{15}{H}\partial\_t\Phi+\frac{k^2}{a^2H^2}\Phi=0.$$

The growing mode solution is given by
Eq. [(13)](#eq-phisol) with

$$f(t)=-\frac{1}{a}j\_1\left(\frac{k}{\sqrt{3}{aH}}\right),$$

where $j\_1$
is the spherical Bessel function of the first kind. Then the gauge
invariant variables $\Psi$, $\Delta$, $\mathcal K$ and $V$ can be
explicitly written through $\Phi$ by using
Eqs. [(24)](#eq-psi), [(25)](#eq-delta), [(26)](#eq-k), [(27)](#eq-v). 
Since $\chi=\beta=0$ in the synchronous gauge, from
Eq. [(18)](#eq-phichi), we obtain

$$\frac{h(t,\mathbf{x})}{\mathcal A g(\mathbf{x})}=-2\int\_0^t \mathrm{d}t'\frac{1}{a^2(t')}\int^{t'}\_0\mathrm{d}t''f(t'').$$

This integration can be numerically performed. Then, by using the
numerical solution of $h(t,\mathbf{x})$, we obtain the perturbation variables
$\xi$, $\kappa$, $A$, $\delta$ and $v$ through
Eqs. [(17)](#eq-psixi), [(19)](#eq-deldel),
[(20)](#eq-vv), [(21)](#eq-kap), [(22)](#eq-xia).  
Specifically, for $H\_{\rm i}=2/L$ and
$t=t\_{\rm i}:=1/(2H\_{\rm i})$, we obtain the values of the geometrical
variables as follows: 

$$\begin{aligned}
    \frac{h(t\_{\rm i},\mathbf{x})}{\mathcal A g(\mathbf{x})} =&0.0370205697380725 L^2, \\
    \frac{\kappa(t\_{\rm i},\mathbf{x})}{\mathcal A g(\mathbf{x})} =&-0.178126451216426, \\
    \frac{\xi(t\_{\rm i},\mathbf{x})}{\mathcal A g(\mathbf{x})} =&0.181157064844222, \\
    \frac{v(t\_{\rm i},\mathbf{x})}{\mathcal A g(\mathbf{x})} =&-0.01470597764359731 L, \\
    \frac{A(t\_{\rm i},\mathbf{x})}{\mathcal A g(\mathbf{x})} =&-0.0725272477763359 L^2.  \end{aligned}$$

### Other useful gauge invariant variables

Another useful set of gauge invariant variables is given by replacing
$\mathcal K$ and $\Xi$ by $\widetilde{\mathcal K}$ and $\widetilde\Xi$
defined as 

$$\begin{aligned}
\widetilde{\mathcal K}:=&\kappa-\left[\frac{1}{2}(1+w)\left(3H-\frac{\Lambda}{H}\right)-\frac{1}{3a^2H}\triangle\right]\left(\beta+v\right), \\
\widetilde \Xi:=&A-\frac{1}{a^2}\left(\beta+v\right). \end{aligned}$$
By definition, these varables are equivalent to the perturbation of the
trace and the traceless part of the extrinsic curvature in the comoving
gauge $v+\beta=0$ or equivalently $u^\mu=n^\mu$. Therefore, these two
variables correspond to the expansion and shear of the fluid four
velocity. From EoM, we obtain $$\begin{aligned}
\widetilde{\mathcal K} =&-\frac{2}{3}\frac{\partial\_t(a\triangle\Phi)}{(1+w)a^3H\left(3H^2-\Lambda\right)}, \\
\widetilde \Xi =&2\frac{\partial\_t(a\Phi)}{(1+w)a^3\left(3H^2-\Lambda\right)}. \end{aligned}$$

Yet another useful vriable is $\widetilde\Psi$ defined as follows:

$$\widetilde \Psi:=2\xi+H(\beta+v)-\frac{1}{6}\triangle h.$$

In the
comoving gauge, we obtain $$\widetilde \Psi=-\frac{1}{4}a^2R,$$

where
$R$ is the Ricci scalar with respect to the 3-metric $\gamma\_{ij}$. It
can be shown that $\partial\_t\widetilde \Psi=0$ for $w=0$.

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
