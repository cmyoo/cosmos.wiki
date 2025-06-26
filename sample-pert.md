The notation is complicatedly mixed from
Refs. [@gourgoulhon20123+1; @Font:2008fka; @shibata2016numerical]. The
relation is written as much as possible.

Fluid quantities and dynamical eqs in 3+1 form {#sec:quantities}
==============================================

We consider the perfect fluid whose energy-momentum tensor is given by

$$T_{\mu\nu}=(\rho + P)u_\mu u_\nu +P g_{\mu\nu},$$ 

where $u^\mu$ is the
fluid four-velocity and the Lorentz factor $\Gamma$ is given by [^1]
$$\Gamma=-u^\mu n_\mu$$ with $n_\mu$ being the normal one-form for the
time slice. We also introduce the velocity relative to the Eulerian
observer $U^\mu$ as [^2] 

$$u^\mu=\Gamma(n^\mu+U^\mu)$$
with $n^\mu U_\mu=0$ and 
$$\Gamma=\left(1-U^iU_i\right)^{-1/2}. 
\label{eq:Gam}$$ 

The fluid energy density measured by the Eulerian
observer is given by 

$$E=T^{\mu\nu}n_\mu n_\nu=\Gamma^2(\rho+P)-P. 
\label{eq:EGam}$$ 

Let us write the proper rest mass energy density as
$\rho_0$. Then, the relativistic specific enthalpy is defined by [^3]

$$h=\frac{\rho+P}{\rho_0}=\frac{\rho_0(1+\varepsilon)+P}{\rho_0},
\label{eq:ent}
%=\frac{\rho_0+\rho_{\rm int}+P}{\rho_0}.$$ 

where $\rho_0\varepsilon$ is
the internal energy. Let $D$ denote the baryon rest mass density
measured by the Eulerian observer as [^4] 

$$D=\rho_0\Gamma. 
\label{eq:DGam}$$

For later convenience, we also introduce the fluid
momentum density measured by the Eulerian observer $p_\mu$ as

$$p_\mu=(E+P)U_\mu. 
\label{eq:pmu}$$ 

Then, the fluid equations are written
as [@gourgoulhon20123+1] 

$$\begin{aligned}
\left(\partial_t-\mathcal L_\beta\right)D&+&D_i(\alpha D U^i)-\alpha K D=0,  \\
\left(\partial_t-\mathcal L_\beta\right)E&+&\alpha\left[D_ip^i-(E+P)(K+K_{ij}U^iU^j)\right]
+p^iD_i\alpha=0,  \\
\left(\partial_t-\mathcal L_\beta\right)p_i&+&
\alpha D_j(P\delta^j_i+p_iU^j)+\left[P\delta^j_i+p_iU^j\right]
D_j\alpha
-\alpha K p_i+ED_i\alpha=0. \end{aligned}$$

These equations can be
rewritten as 

$$\begin{aligned}
\partial_t(\sqrt{\gamma}D)&+&\partial_i\left[\alpha\sqrt{\gamma}D\left(U^i-\frac{\beta^i}{\alpha}\right)\right]=0,  \\
\partial_t(\sqrt{\gamma}E)&+&\partial_i\left[\alpha\sqrt{\gamma}\left(p^i-\frac{\beta^i}{\alpha}E\right)\right]
+\sqrt{\gamma}\left(p^i\partial_i\alpha-\alpha S_{ij}K^{ij}\right)=0,  \\
\partial_t(\sqrt{\gamma}p_i)&+&\partial_j \left[\alpha\sqrt{\gamma}\left\{p_i\left(U^j-\frac{\beta^j}{\alpha}\right)+\delta^j_iP\right\}\right]\cr
&&+\sqrt{\gamma}\left(E\partial_i\alpha-p_j\partial_i\beta^j+\frac{1}{2}\alpha S_{jk}\partial_i\gamma^{jk}\right)=0, \end{aligned}$$

where 

$$S_{ij}=(E+P)U_iU_j+P\gamma_{ij}.$$

Let us define the following
variables: 

$$\begin{aligned}
\rho_*&=&\sqrt{\gamma}D,\\
S_0&=&\sqrt{\gamma}E,\\
S_i&=&\sqrt{\gamma}p_i. \end{aligned}$$

Then, the equations can be
rewritten as 

$$\begin{aligned}
\partial_t\rho_*&+&\partial_i\left[\rho_*V^i\right]=0,  
\label{eq:continuity}\\
\partial_tS_0&+&\partial_i\left[S_0V^i+P\sqrt{\gamma}(V^i+\beta^i)\right]
+S^iD_i\alpha-\alpha \sqrt{\gamma}S_{ij}K^{ij}=0,  
\label{eq:energycons}\\
\partial_tS_i&+&\partial_j \left[S_iV^j+\alpha\sqrt{\gamma}\delta^j_iP\right]+S_0D_i\alpha-S_j\partial_i\beta^j+\frac{1}{2}\alpha \sqrt{\gamma}S_{jk}\partial_i\gamma^{jk}=0, 
\label{eq:euler}\end{aligned}$$

where we have introduced $V^i$ as

$$V^i=\alpha U^i-\beta^i,$$

and used the following relations

$$\alpha p^i-E\beta^i=EV^i+P(V^i+\beta^i).$$

Note that $V^i=u^i/u^0$.
[^5] We solve the above equations for the dynamical variables $\rho_*$,
$S_0$ and $S_i$. The so-called primitive variables are $\rho$, $V^i$ and
$\varepsilon$. The fluxes are given by 

$$\begin{aligned}
f_{\rho_*}^i&=&\rho_*V^i, \\
f_{S_0}^i&=&S_0V^i+\sqrt{\gamma}P(V^i+\beta^i), \\
f_{S_j}^i&=&S_jV^i+\alpha\sqrt{\gamma}\delta^i_jP. \end{aligned}$$

We
note that the variable $\gamma$ in the fluxes can be evaluated by
$\gamma={\rm e}^{12\psi}\tilde \gamma
={\rm e}^{12\psi}f$ with $f$ being the determinant of the reference flat
metric.

From the Jacobi matrix of the fluxes, we obtain the following expression
for the three characteristic speeds for three directions:

$$\begin{aligned}
\lambda_0^i&=&V^i,\\ 
\lambda_\pm^i&=&
\frac{\alpha}{1-U^2c_{\rm s}^2}\left\\{U^i(1-c_{\rm s}^2)
\pm c_{\rm s}\sqrt{(1-U^2)\left[\gamma^{ii}(1-U^2c_{\rm s}^2)-(1-c_{\rm s}^2)U^iU^i\right]}\right\\}, \end{aligned}$$

where $c_{\rm s}$ is the sound velocity defined by

$$c_{\rm s}^2=\left(\frac{\partial P}{\partial\rho}\right)_s$$

with
fixed specific entropy $s$.

Primitive variables from dynamical variables {#sec:vartrans}
============================================

The equations between the primitive variables and the conserved
variables are given by 

$$\begin{aligned}
P&=&P(\rho,\varepsilon), 
\label{eq:ptod1}\\
\rho_*&=&\sqrt{\gamma}\Gamma\frac{\rho}{1+\varepsilon}, 
\label{eq:ptod2}\\
S_0&=&\sqrt{\gamma}\left[\Gamma^2(\rho+P)-P\right], 
\label{eq:ptod3}\\
S_i&=&\sqrt{\gamma}\left(E+P\right)U_i
=\frac{1}{\alpha}\left(S_0+\sqrt{\gamma}P\right)\gamma_{ij}\left(V^j+\beta^j\right). 
\label{eq:ptod4}\end{aligned}$$

We need to invert these equations to
obtain the primitive variables from the dynamical variables.

From Eqs. [\[eq:Gam\]](#eq:Gam){reference-type="eqref"
reference="eq:Gam"} and [\[eq:pmu\]](#eq:pmu){reference-type="eqref"
reference="eq:pmu"}, we obtain 

$$\Gamma^2p^2=(E+P)^2(\Gamma^2-1), 
\label{eq:Gam2p2}$$

where $p^2=p^\mu p_\mu$. From
Eq. [\[eq:EGam\]](#eq:EGam){reference-type="eqref" reference="eq:EGam"},
we find 

$$\Gamma^2=\frac{E+P}{\rho+P}. 
\label{eq:Gam2}$$ 

Substituting
Eq. [\[eq:Gam2\]](#eq:Gam2){reference-type="eqref" reference="eq:Gam2"},
into Eq. [\[eq:Gam2p2\]](#eq:Gam2p2){reference-type="eqref"
reference="eq:Gam2p2"}, we obtain 

$$p^2-E^2-(P-\rho)E+\rho P=0. 
\label{eq:Prho}$$

Barotropic EoM {#sec:baro}
--------------

Let us assume $P=P(\rho)$. In this case, we need not solve the
continuity equation
[\[eq:continuity\]](#eq:continuity){reference-type="eqref"
reference="eq:continuity"} unless we are interested in the value of the
internal energy. Since the values of $E$ and $p_i$ can be calculated
from the dynamical variables $S_0$ and $S_i$,
Eq. [\[eq:Prho\]](#eq:Prho){reference-type="eqref" reference="eq:Prho"}
can be regarded as an equation to get the value of $\rho$ with a given
equation of state $P=P(\rho)$. Once the value of $\rho$ is calculated,
the value of $\Gamma$ is given by
Eq. [\[eq:Gam2\]](#eq:Gam2){reference-type="eqref" reference="eq:Gam2"}.
From Eq. [\[eq:ptod4\]](#eq:ptod4){reference-type="eqref"
reference="eq:ptod4"}, the value of $V^i$ is given by

$$V^i=\alpha U^i-\beta^i=\alpha\frac{\gamma^{ij}S_j}{S_0+\sqrt{\gamma}P}-\beta^i.$$

The value of $\varepsilon$ is given by

$$\varepsilon=\frac{\rho-\rho_0}{\rho_0}=\frac{\sqrt{\gamma}\Gamma\rho-\rho_*}{\rho_*}. 
\label{eq:varep}$$

For the case $P=w\rho$, we obtain

$$\rho=\frac{1}{2w}\left[-(1-w)E+\sqrt{E^2(1-w)^2+4w(E^2-p^2)}\right].$$

From Eq. [\[eq:Gam2\]](#eq:Gam2){reference-type="eqref"
reference="eq:Gam2"}, the value of $\Gamma$ is given by

$$\Gamma^2=\frac{E+w\rho}{(1+w)\rho}.$$ 

From the conservation equation
$u^\mu\nabla_\nu T_\mu^\nu=0$ and the continuity equation
$\nabla_\mu(\rho_0 u^\mu)=0$, we obtain

$$\mathrm{d}\ln(1+\varepsilon)=w\mathrm{d}\ln\rho_0.$$

Then, the value
of $\varepsilon$ is given by 

$$\varepsilon=C\rho_0^w-1,$$

or,
equivalently, 

$$\varepsilon=\varepsilon_\rho:=C'\rho^{w/(1+w)}-1, 
\label{eq:vareps}$$ 

where $C$ and $C'$ are integration constants fixed
by the initial condition. If we solve
Eq. [\[eq:continuity\]](#eq:continuity){reference-type="eqref"
reference="eq:continuity"}, the value of $\varepsilon$ calculated by
Eq. [\[eq:varep\]](#eq:varep){reference-type="eqref"
reference="eq:varep"} should be consistent with
Eq. [\[eq:vareps\]](#eq:vareps){reference-type="eqref"
reference="eq:vareps"}.

Flux calculation scheme
=======================

For the flux calculation, we use a central scheme with MUSCL (Mono
Upstream-centered Scheme for Conserva-tion
Laws) [@2000JCoPh.160..241K; @Shibata:2005jv].

For simplicity, let us consider the following 1-dimensional equation in
a conserved form: 

$$\partial_t u +\partial_x f(u)=0.$$ 

We evaluate the
flux in a finite difference formula through the values at mid-points
between two grid points as follows:

$$\partial_t u=-\frac{1}{\Delta x}\left(f_{i+1/2}-f_{i-1/2}\right). 
\label{eq:evo}$$

In order to evaluate $f_{i\pm1/2}$, we first introduce the following
variables for the value of $u$ at the point specified by $i+1/2$:

$$\begin{aligned}
(u_L)_{i+1/2}&=&u_i+\frac{1}{4}\left((1-\kappa)(\bar \Delta_-)_i+(1+\kappa)(\bar \Delta_+)_i\right),
\label{eq:uL}\\
(u_R)_{i+1/2}&=&u_{i+1}-\frac{1}{4}\left((1-\kappa)(\bar \Delta_+)_{i+1}+(1+\kappa)(\bar \Delta_-)_{i+1}\right), 
\label{eq:uR}\end{aligned}$$

where $\kappa$ is a parameter to specify
the way to the interpolation, and $(\bar \Delta_\pm)_i$ is defined by

$$\begin{aligned}
(\bar \Delta_+)_i&=&{\rm minmod}((\Delta_+)_i,b(\Delta_-)_i),\\
(\bar \Delta_-)_i&=&{\rm minmod}((\Delta_-)_i,b(\Delta_+)_i)\end{aligned}$$

with 

$$\begin{aligned}
(\Delta_+)_i&=&u_{i+1}-u_i,\\
(\Delta_-)_i&=&u_i-u_{i-1}.\end{aligned}$$

The function minmod($a$,$b$)
returns 0 if $a$ and $b$ have different signs, and if not, the value of
one of the arguments which has a smaller absolute value. That is,

$${\rm minmod}(a,b)={\rm sign}(a){\rm max}(0,{\rm min}(|a|,{\rm sign}(a) b)).$$

Then, the flux is evaluated as

$$f=\frac{1}{2}\left(f(u_L)+f(u_R)-a^*(u_R-u_L)\right),$$

where $a^*$ is
the value of the fastest characteristic speed given by

$$a^*={\rm max}\{|\lambda_{0L}|,|\lambda_{+L}|,|\lambda_{-L}|,|\lambda_{0R}|,|\lambda_{+R}|,|\lambda_{-R}|\}.$$

Consistency check 
=================

We solve the hydro-dynamic
equations [\[eq:continuity\]](#eq:continuity){reference-type="eqref"
reference="eq:continuity"},
[\[eq:energycons\]](#eq:energycons){reference-type="eqref"
reference="eq:energycons"} and
[\[eq:euler\]](#eq:euler){reference-type="eqref" reference="eq:euler"}
by a central scheme briefly explained in the previous section. As a
first check, let us compare our non-linear calculation with a linear
perturbation solution. The linear perturbation equations and useful
gauge invariant variables are summarized in Appendix. For simplicity, we
consider the following single-mode perturbation:
$$\Phi(t,\bm x)=\mathcal A f(t)g(\bm x)=\mathcal A f(t) \sum_{i=1}^3 \cos(k x_i), 
\label{eq:Phisol}$$ where each component $x_i$ denotes the spatial
coordinates $x$, $y$ and $z$, and $f(t)$ gives the growing mode solution
of the master equation
[\[eq:forPhi\]](#eq:forPhi){reference-type="eqref"
reference="eq:forPhi"}. In the following calculation, we set $w=1/3$,
$k=\pi/L$, $H_{\rm i}=2/L$ and $\mathcal A=0.01$, where $H_{\rm i}$ and
$L$ are the initial Hubble parameter and the size of the numerical box.
The initial scale factor is set to be 1. The calculation is performed in
the domain $-L\leq x\leq L$, $0\leq y\leq L$ and $0\leq z\leq L$ The
coordinate length $L$ is covered by 36 grid points with grids on both
ends. The gauge is fixed by $\alpha=\beta^i=0$ for convenience in
comparison with linear perturbation. We note that the initial
configurations of the fluid dynamical variables are set so that the
constraint equations [\[eq:hamcon\]](#eq:hamcon){reference-type="eqref"
reference="eq:hamcon"} and
[\[eq:momcon\]](#eq:momcon){reference-type="eqref"
reference="eq:momcon"} are satisfied. That is, we need not solve the
constraint equations but calculate the value of $S_0=\sqrt{\gamma}E$ and
$S_i=\sqrt{\gamma}p_i$ from the geometrical variables through constraint
equations [\[eq:hamcon\]](#eq:hamcon){reference-type="eqref"
reference="eq:hamcon"} and
[\[eq:momcon\]](#eq:momcon){reference-type="eqref"
reference="eq:momcon"}.

Let us compare our result with that given by the linearized equations.
In Fig. [1](#fig:kap){reference-type="ref" reference="fig:kap"}, we show
the value of $\kappa$ defined by $$\kappa=-\frac{K+3H}{3H}.$$ The
deviation between the numerical solution and the linearized solution can
be regarded as the effect of the non-linearity.

![The value of $\kappa$ on $x$ axis is depicted as a function of $x$ for
each time. ](kap.pdf){#fig:kap}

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
Fig. [1](#fig:kap){reference-type="ref" reference="fig:kap"}, where
$H(t)=1/(2t)$.

Cosmological conformal 3+1 decomposition {#sec:ccdec}
========================================

We refer to [@Harada:2015yda] for this section. Following
Ref.[@Shibata:1999zs], we decompose the spatial metric and the extrinsic
curvature $K_{ij}$ as follows: $$\begin{aligned}
    \gamma_{ij}&=&\psi^4a(t)^2\tilde\gamma_{ij}\\
    K_{ij}&=&\psi^4a^2\tilde A_{ij}+\frac{\gamma_{ij}}{3}K,
    \label{eq:decK}\end{aligned}$$ where $a(t)$ is the scale factor of
the background homogeneous and isotropic universe, $K$ is the trace of
the extrinsic curvature, and we choose $\tilde\gamma_{ij}$ such that
${\rm det}(\tilde \gamma_{ij})$ is time independent and equal to
${\rm det}(f_{ij})$ with $f_{ij}$ being flat metric components.
Hereafter, we raise and lower the indices of an object with tilde by
using $\tilde \gamma_{ij}$ and its inverse $\tilde \gamma^{ij}$. From
Eq. ([\[eq:decK\]](#eq:decK){reference-type="ref" reference="eq:decK"}),
we find $\tilde\gamma^{ij}\tilde A_{ij}=0$. We define three covariant
derivatives $D_i$, $\tilde D_i$ and $\mathcal D_i$ as the covariant
derivatives associated with $\gamma_{ij}$, $\tilde\gamma_{ij}$ and
$f_{ij}$, respectively.

From the definition of the extrinsic curvature, we obtain
$$\begin{aligned}
        (\partial_t-\mathcal L_\beta)\psi&=&-\frac{\dot a}{2a}\psi+\frac{\psi}{6}\left(-\alpha K+\mathcal D_k\beta^k\right),
    \label{eq:psievo}\\
    (\partial_t-\mathcal L_\beta)\tilde \gamma_{ij}&=&-2\alpha \tilde A_{ij}-\frac{2}{3}\tilde \gamma_{ij} \mathcal D_k \beta^k. 
    \label{eq:gammaevo}\end{aligned}$$ The Hamiltonian and momentum
constraints are given by $$\begin{aligned}
    &&\tilde\triangle\psi=\frac{\tilde R^i_i}{8}\psi-2\pi\psi^5a^2E-\frac{\psi^5a^2}{8}\left(\tilde A_{ij}\tilde A^{ij}-\frac{2}{3}K^2+2\Lambda\right),
    \label{eq:hamcon}\\
    &&\tilde D^j(\psi^6 \tilde A_{ij})-\frac{2}{3}\psi^6\tilde D_i K=8\pi p_i \psi^6,  
    \label{eq:momcon}\end{aligned}$$ where $\tilde R_{ij}$ is the Ricci
curvature tensor with respect to the metric $\tilde \gamma_{ij}$. The
evolution equations are written as $$\begin{aligned}
    (\partial_t-\mathcal L_\beta)\tilde A_{ij}&=&\frac{1}{a^2\psi^4}\left[\alpha\left(R_{ij}-\frac{8\pi}{a^2\psi^4}S_{ij}\right)-D_iD_j\alpha\right]_{\rm TL}\cr
    &&+\alpha\left(K\tilde A_{ij}-2\tilde A_{ik}\tilde A^k_j\right)-\frac{2}{3}\tilde A_{ij}\mathcal D_k\beta^k, 
    \label{eq:Aevo}\\
    (\partial_t-\mathcal L_\beta)K&=&\alpha\left(\tilde A_{ij}\tilde A^{ij}+\frac{1}{3}K^2-\Lambda\right)-D_kD^k\alpha+4\pi\alpha(E+S^k_k), 
    \label{eq:Kevo}\end{aligned}$$ where $R_{ij}$ is the Ricci curvature
tensor with respect to the metric $\gamma_{ij}$, TL denotes the
trace-less part of the object, and $\mathcal L_\beta$ is the Lie
derivative along $\beta^i$.

The hydrodynamical equations are written in the form $$\begin{aligned}
&&\left[\psi^{6}a^{3}\left\{(\rho+P)\Gamma^{2}-P\right\}\right]_{,t}
+\frac{1}{\sqrt{f}}\left[\sqrt{f}
\psi^{6}a^{3}\left\{(\rho+P)\Gamma^{2}-P\right\}V^{l}\right]_{,l}
\nonumber \\
&=&-\frac{1}{\sqrt{f}}\left[\sqrt{f}\psi^{6}a^{3}P(V^{l}+\beta^{l})\right]_{,l}
+\alpha\psi^{6}a^{3}PK
-\alpha^{-1}\alpha_{,l}\psi^{6}a^{3}\Gamma^{2}(\rho+P)(V^{l}+\beta^{l})
\nonumber \\
&&
 +\alpha^{-1}\psi^{10}a^{5}\Gamma^{2}(\rho+P)(V^{l}+\beta^{l})(V^{m}+\beta^{m})\left(\tilde{A}_{lm}+\frac{\tilde{\gamma}_{lm}}{3}K\right), 
\label{eq:Hyd_ene}\\
&&(\Gamma\psi^{6}a^{3}(\rho+P)u_{j})_{,t}+\frac{1}{\sqrt{f}}(\sqrt{f}
\Gamma\psi^{6}a^{3}(\rho+P)V^{k}u_{j})_{,k} \nonumber \\
&&=-\alpha\psi^{6}a^{3}P_{,j}+\Gamma\psi^{6}a^{3}(\rho+P)
\left(-\Gamma\alpha_{,j}+u_{k}\beta^{k}_{,j}-\frac{u_{k}u_{l}}{2u^{t}}\gamma^{kl}_{,j}\right). 
\label{eq:Hyd_mom}\end{aligned}$$

Linear perturbation equations {#sec:linear}
=============================

For simplicity, we focus on the case $P=w\rho$ hereafter. In this
section, we consider the linear perturbation on a background homogeneous
and isotropic spatially flat spacetime. We denote the small parameter
with respect to the perturbation amplitude as $\epsilon$. Then, the
order of each variable introduced in
Sec. [5](#sec:ccdec){reference-type="ref" reference="sec:ccdec"} is
given as follows:
$$\psi=1+\mathcal O(\epsilon),~\gamma_{ij}=f_{ij}+\mathcal O(\epsilon),
~K=-3H+ O(\epsilon),~\tilde A_{ij}= O(\epsilon),~
\rho=\rho_{\rm b}+ O(\epsilon),$$ where $H$ is the background Hubble
expansion rate and $\rho_{\rm b}=3H^2/(8\pi)$.

We introduce the followig perturbation variables of
$\mathcal O(\epsilon)$: $$\begin{aligned}
\xi&:=&\psi-1, \\
\chi&:=&\alpha-1, \\
\kappa&:=&-\frac{K+3H}{3H}, \\
\delta&:=&\frac{\rho-\rho_{\rm b}}{\rho_{\rm b}}, \\
h_{ij}&:=&\tilde \gamma_{ij}-f_{ij}. \end{aligned}$$ Since we are
interested in the scalar perturbation, introducing the two scalar
variables $h$ and $A$, we assume that $h_{ij}$ and $\tilde A_{ij}$ are
respectively given as $$\begin{aligned}
h_{ij}&=&\left(\mathcal D_i\mathcal D_j -\frac{1}{3}f_{ij}\triangle\right)h, \\
\tilde A_{ij}&=&\left(\mathcal D_i\mathcal D_j -\frac{1}{3}f_{ij}\triangle\right)A. \end{aligned}$$
Then, in the linear order, EoM can be written as follows:
$$\begin{aligned}
\triangle \xi&=&\frac{1}{12}\triangle\triangle h -\frac{3}{4}a^2(H^2-3\Lambda)\delta+\frac{3}{2}a^2H^2\kappa, \\
\triangle A&=&-3H\kappa+\frac{3}{2}(3H^2-\Lambda)(1+w)(v+\beta), \\
\partial_t A&=&\frac{1}{a^2}\left(-2\xi+\frac{1}{6}\triangle h -\chi\right)-3HA, \\
\partial_t \xi&=&\frac{1}{2}H(\chi+\kappa)+\frac{1}{6a^2}\triangle \beta, \\
\partial_t \kappa&=&-\frac{1}{2}(1+w)\left(3H-\frac{\Lambda}{H}\right)\chi+\frac{1}{3a^2H}\triangle \chi\cr
            &&-\frac{1}{2}\left[(1-3w)H+(1+w)\frac{\Lambda}{H}\right]\kappa 
            -\frac{1}{6}(1+3w)\left(3H-\frac{\Lambda}{H}\right)\delta, \\
\partial_t h&=&-2A+\frac{2}{a^2}\beta, \\
6\partial_t\xi+\partial_t \delta&=&-(1+w)\frac{1}{a^2}\triangle v-w\frac{1}{a^2}\triangle \beta -3wH(\chi+\kappa), \\
\partial_t v+\partial_t \beta&=&3wH(v+\beta)-\frac{w}{1+w}\delta-\chi. \end{aligned}$$

A useful set of gauge invariant variables is given by $$\begin{aligned}
\Psi&:=&2\xi+H\left(\beta-\frac{1}{2}a^2\partial_th\right)-\frac{1}{6}\triangle h, 
\label{eq:Psixi}\\
\Phi&:=&\chi+\partial_t \left(\beta-\frac{1}{2}a^2\partial_t h\right), 
\label{eq:Phichi}\\
\Delta&:=&\delta-3(1+w)H(\beta+v), 
\label{eq:Deldel}\\
V&:=&\frac{v}{a}+\frac{1}{2}a\partial_t h, 
\label{eq:Vv}\\
\mathcal K&:=&\kappa-\left[\frac{1}{2}(1+w)\left(3H-\frac{\Lambda}{H}\right)-\frac{1}{3a^2H}\triangle\right]\left(\beta-\frac{1}{2}a^2\partial_th\right), 
\label{eq:Kap}
\\
\Xi&:=&A-\frac{1}{a^2}\left(\beta-\frac{1}{2}a^2\partial_t h\right). 
\label{eq:XiA}\end{aligned}$$ EoM can be reduced to the following
equations: $$\begin{aligned}
0&=&a\partial_t\left(a\partial_t\Phi\right)+3(1+w)a^2H\partial_t\Phi 
-w \triangle\Phi 
+(1+w)a^2\Lambda \Phi, 
\label{eq:forPhi}\\
\Psi&=&-\Phi, 
\label{eq:Psi}\\
\Delta&=&\frac{2}{a^2(3H^2-\Lambda)}\triangle \Phi, 
\label{eq:Delta}\\
\mathcal K&=&-\frac{1}{aH}\partial_t(a\Phi), 
\label{eq:K}\\
V&=&-\frac{2}{(1+w)a^2(3H^2-\Lambda)}\partial_t(a\Phi), 
\label{eq:V}\\
\Xi&=&0. \end{aligned}$$ Therefore, a linear solution is described by a
solution of Eq. [\[eq:forPhi\]](#eq:forPhi){reference-type="eqref"
reference="eq:forPhi"}.

Solution of the perturbation equations with the synchronous gauge {#sec:sols_synchronous}
=================================================================

In the synchronous gauge given by $\alpha=\beta^i=0$, for the single
mode perturbation in the radiation-dominated universe, the master
equation [\[eq:forPhi\]](#eq:forPhi){reference-type="eqref"
reference="eq:forPhi"} can be rewritten as
$$\frac{3}{H^2}\partial_t^2\Phi+\frac{15}{H}\partial_t\Phi+\frac{k^2}{a^2H^2}\Phi=0.$$
The growing mode solution is given by
Eq. [\[eq:Phisol\]](#eq:Phisol){reference-type="eqref"
reference="eq:Phisol"} with
$$f(t)=-\frac{1}{a}j_1\left(\frac{k}{\sqrt{3}{aH}}\right),$$ where $j_1$
is the spherical Bessel function of the first kind. Then the gauge
invariant variables $\Psi$, $\Delta$, $\mathcal K$ and $V$ can be
explicitly written through $\Phi$ by using
Eqs. ([\[eq:Psi\]](#eq:Psi){reference-type="ref" reference="eq:Psi"},
[\[eq:Delta\]](#eq:Delta){reference-type="ref" reference="eq:Delta"},
[\[eq:K\]](#eq:K){reference-type="ref" reference="eq:K"},
[\[eq:V\]](#eq:V){reference-type="ref" reference="eq:V"}). Since
$\chi=\beta=0$ in the synchronous gauge, from
Eq. [\[eq:Phichi\]](#eq:Phichi){reference-type="eqref"
reference="eq:Phichi"}, we obtain
$$\frac{h(t,\bm x)}{\mathcal A g(\bm x)}=-2\int_0^t \mathrm{d}t'\frac{1}{a^2(t')}\int^{t'}_0\mathrm{d}t''f(t'').$$
This integration can be numerically performed. Then, by using the
numerical solution of $h(t,\bm x)$, we obtain the perturbation variables
$\xi$, $\kappa$, $A$, $\delta$ and $v$ through
Eqs. ([\[eq:Psixi\]](#eq:Psixi){reference-type="ref"
reference="eq:Psixi"}, [\[eq:Deldel\]](#eq:Deldel){reference-type="ref"
reference="eq:Deldel"}, [\[eq:Vv\]](#eq:Vv){reference-type="ref"
reference="eq:Vv"}, [\[eq:Kap\]](#eq:Kap){reference-type="ref"
reference="eq:Kap"}, [\[eq:XiA\]](#eq:XiA){reference-type="ref"
reference="eq:XiA"}). Specifically, for $H_{\rm i}=2/L$ and
$t=t_{\rm i}:=1/(2H_{\rm i})$, we obtain the values of the geometrical
variables as follows: $$\begin{aligned}
    \frac{h(t_{\rm i},\bm x)}{\mathcal A g(\bm x)}&=&0.0370205697380725 L^2, \\
    \frac{\kappa(t_{\rm i},\bm x)}{\mathcal A g(\bm x)}&=&-0.178126451216426, \\
    \frac{\xi(t_{\rm i},\bm x)}{\mathcal A g(\bm x)}&=&0.181157064844222, \\
    \frac{v(t_{\rm i},\bm x)}{\mathcal A g(\bm x)}&=&-0.01470597764359731 L, \\
    \frac{A(t_{\rm i},\bm x)}{\mathcal A g(\bm x)}&=&-0.0725272477763359 L^2.  \end{aligned}$$

Other useful gauge invariant variables {#sec:other_gauge_var}
======================================

Another useful set of gauge invariant variables is given by replacing
$\mathcal K$ and $\Xi$ by $\widetilde{\mathcal K}$ and $\widetilde\Xi$
defined as $$\begin{aligned}
\widetilde{\mathcal K}&:=&\kappa-\left[\frac{1}{2}(1+w)\left(3H-\frac{\Lambda}{H}\right)-\frac{1}{3a^2H}\triangle\right]\left(\beta+v\right), \\
\widetilde \Xi&:=&A-\frac{1}{a^2}\left(\beta+v\right). \end{aligned}$$
By definition, these varables are equivalent to the perturbation of the
trace and the traceless part of the extrinsic curvature in the comoving
gauge $v+\beta=0$ or equivalently $u^\mu=n^\mu$. Therefore, these two
variables correspond to the expansion and shear of the fluid four
velocity. From EoM, we obtain $$\begin{aligned}
\widetilde{\mathcal K}&=&-\frac{2}{3}\frac{\partial_t(a\triangle\Phi)}{(1+w)a^3H\left(3H^2-\Lambda\right)}, \\
\widetilde \Xi&=&2\frac{\partial_t(a\Phi)}{(1+w)a^3\left(3H^2-\Lambda\right)}. \end{aligned}$$

Yet another useful vriable is $\widetilde\Psi$ defined as follows:
$$\widetilde \Psi:=2\xi+H(\beta+v)-\frac{1}{6}\triangle h.$$ In the
comoving gauge, we obtain $$\widetilde \Psi=-\frac{1}{4}a^2R,$$ where
$R$ is the Ricci scalar with respect to the 3-metric $\gamma_{ij}$. It
can be shown that $\partial_t\widetilde \Psi=0$ for $w=0$.

[^1]: $\Gamma$ is $W$ in Font [@Font:2008fka] and $w$ in
    Shibata [@shibata2016numerical].

[^2]: $U^i$ is $v^i$ in Font [@Font:2008fka].

[^3]: $\rho_0$ is $\rho$ in Shibata [@shibata2016numerical].

[^4]: $D$ is $m_{\rm B}\mathcal  N_{\rm B}$ in
    Gourgoulhon [@gourgoulhon20123+1].

[^5]: $V^i$ is $v^i$ in Shibata [@shibata2016numerical].
