# COSMOS :: Class description on Fmv0

- This class defines the structure of variables in the three dimensional box.

## Fmv0 :: Variables

### general parameters and variables

|type|name|description|
|:-|:-|:-|
| bool | fluidevo |  on/off switch for fluid evolution |
| bool | scalarevo |  on/off switch for scalar evolution |
| bool | curveval |  on/off switch for curvature evaluation |
| bool | hform |  horizon formation flag |
| bool | exc |  excision flag |
| bool | mrf |  mesh refinement flag |
| short int\* | rotsign |  sign for y=0 boundary rotation |
| short int\* | refsign |  sign for reflection boundary |
| int |tab |  tab for refinement boundary |
| int |jmax,jmin | maximum/minimum number of grid points for $x$ |
| int |kmax,kmin | maximum/minimum number of grid points for $y$ |
| int |lmax,lmin | maximum/minimum number of grid points for $z$ |
| int |jui,jli | maximum/minimum grid number to evolve for $x$ |
| int |kui,kli | maximum/minimum grid number to evolve for $y$ |
| int |lui,lli | maximum/minimum grid number to evolve for $z$  |
| int |nx,ny,nz | number of grid points for $x,y,z$ |
| int |nn,nc,nv | number of variables, constraints and outputs  |
| int |nt | number of energy momentum tensor |
| int |npr | number of primitive variables of fluids |
| int |nsc,nscp | number for scalar field and its momentum |
| int |jhm,khm,lhm | grid point of max Hamiltonian constraint violation |
| int |jmm,kmm,lmm | grid point of max Momentum constraint violation |
| int |jkm,kkm,lkm | grid point of max Kretchmann invariant |
| int |jwm,kwm,lwm | grid point of max Weyl invariant |
| int |ipolo | order of interpolation |
| int |exg | excision grid number |
| int |layn | layer number |
| int |jjmin | minimum j for constraint check |
| int |kkmin | minimum k for constraint check |
| int |llmin | minimum l for constraint check |
| int |jjmax | maximum j for constraint check |
| int |kkmax | maximum k for constraint check |
| int |llmax | maximum l for constraint check |
| double |xu,xl | maximum/minimum of coordinate length for $x$|
| double |yu,yl | maximum/minimum of coordinate length for $y$|
| double |zu,zl | maximum/minimum of coordinate length for $z$|
| double |dx,dy,dz,dvol |  grid intervals $(x,y,z)$ and volume element |
| double |dxi,dyi,dzi | inverse of grid intervals for $(x,y,z)$ |
| double |dxi2,dyi2,dzi2 | dx/2 for convenience $(x,y,z)$ |
| double |dxi4,dyi4,dzi4 | dx/4 for convenience $(x,y,z)$ |
| double |dxi12,dyi12,dzi12 | dx/12 for convenience $(x,y,z)$ |
| double |dxi24,dyi24,dzi24 | dx/24 for convenience $(x,y,z)$ |
| double |t,dt,dt0,dtp,dtpp | time and its intervals dtp:previous dtpp:one before previous |
| double |tmax | maximum time |
| double |cfl | CFL condition |
| double |etaa,etab,etabb | gauge parameters |
| double |KOep | Kreiss-Oliger dissipation coefficient |
| double |amp | amplitude of inhomogeneous grid |
| double |lambda | cosmological constant |
| double |pi2,pi4,pi8,pi16 | $2\pi$, $4\pi$, $8\pi$, $16\pi$ |


### constraints and curvature invariants

|type|name|description|
|:-|:-|:-|
| double |ham,hammax,mom,mommax |  values of constraint violation |
| double |dGam | deviation of Gamma: constraint |
| double |dGammax | deviation of Gamma: constraint |
| double |Kremax | value of max Kretchmann invariant |
| double |Weylmax | value of max Weyl invariant |

### fluid parameters

|type|name|description|
|:-|:-|:-|
| double |kap\_MUSCL,b\_minmod | parameters for MUSCL interpolation |
| double |fluidw |  parameter for fluid EOS |

### scalar field parameters

|type|name|description|
|:-|:-|:-|
| double |scalarm | mass parameter for scalar field |


### parameters for initial data and settings

|type|name|description|
|:-|:-|:-|
| double |Hb | initial Hubble |
| double |tini | initial time |
| double |tk2 | initial trK^2 |
| double |dtk | dtrk/dt for maximal slice |
| double |boxL | boxsize |

### coordinates and buffers

|type|name|description|
|:-|:-|:-|
| int\* |ju,jl | from innermost grid to outermost buffer grid for $x$|
| int\* |ku,kl | from innermost grid to outermost buffer grid for $y$ |
| int\* |lu,ll | from innermost grid to outermost buffer grid for $z$ |
| double\* |x | coordinate $x$ |
| double\* |y | coordinate $y$ |
| double\* |z | coordinate $z$ |

### boundary flags

|type|name|description|
|:-|:-|:-|
| int\*\*\* |bflag | flag used for excsion |
| int\*\*\* |hflag | horizon flag |
| int\*\*\* |fmrflag | flag for the existence of higher layer |


### dynamical variables

- Dynamical variables are basically defined as four dimensional arrays, which the last three indeces are used for the three dimensional grid whereas the first index is for various variables like metric components.  The corresponding number of the first index is as follows.

|type|name|description|
|:-|:-|:-|
| double\*\*\*\* |bv | variables (GAUGE,BSSN,fluid,[scalar]) |
| double\*\*\*\* |dbv | fluxes (GAUGE,BSSN,fluid,[scalar]) |
| double\*\*\*\* |bv0 | variables at previous step |
| double\*\*\*\* |bv1 | variables at two steps before |
| double\*\*\*\* |bvr | variables (for Runge-Kutta integration) |


 - Gauge

|index|0|1|2|3|4|5|6|
|-|-|-|-|-|-|-|-|
|variable|$\alpha$|$\beta^x$|$\beta^y$|$\beta^z$|$B^x$|$B^y$|$B^z$|

 - Metric
 
|index|7|8|9|10|11|12|13|
|-|-|-|-|-|-|-|-|
|variable|$\gamma_{xx}$|$\gamma_{yy}$|$\gamma_{zz}$|$\gamma_{xy}$|$\gamma_{xz}$|$\gamma_{yz}$|$\psi$|


 - Extrinsic Curvature
    
|index|14|15|16|17|18|19|20|
|-|-|-|-|-|-|-|-|
|index|$\tilde{A}_{xx}$|$\tilde{A}_{yy}$|$\tilde{A}_{zz}$|$\tilde{A}_{xy}$|$\tilde{A}_{xz}$|$\tilde{A}_{yz}$|$K$|

 - Auxiliary variable $\tilde{\Gamma}^i$

|index|21|22|23|
|-|-|-|-|
|variable|$\tilde{\Gamma}^x$|$\tilde{\Gamma}^y$|$\tilde{\Gamma}^z$|
 
 - in case that both fluid and scalar field exist

|index|24|25|26|27|28|29|30|
|-|-|-|-|-|-|-|-|
|variable|$E$|$p_x$|$p_y$|$p_z$|$N_B$|$\phi$|$\Pi$|

 - in case that only scalar field exists

|index|24|25|
|-|-|-|
|variable|$\phi$|$\Pi$|

### fluid fluxes and primitive variables

|type|name|description|
|:-|:-|:-|
| double\*\*\*\* |flux\_x |  deposit for x-flux at i-1/2 |
| double\*\*\*\* |flux\_y |  deposit for y-flux at i-1/2 |
| double\*\*\*\* |flux\_z |  deposit for z-flux at i-1/2 |
| double\*\*\*\* |primv |  primitive variables of fluid |

- primitive variables of fluid

|index|0|1|2|3|4|
|:-|:-|:-|:-|:-|:-|
|variable|$\rho$|$V^x$|$V^y$|$V^z$|$\epsilon$|

### temporary variable

|type|name|description|
|:-|:-|:-|
| double\*\*\* |psi | for initial data setup |


### geometrical variables for inhomogeneous coordinate

|type|name|description|
|:-|:-|:-|
| double\* |flat\_df2x |  flat metric variables |
| double\* |flat\_df2y |  flat metric variables |
| double\* |flat\_df2z |  flat metric variables |
| double\* |flat\_Gamx |  bar Gamma\_ux\_xx |
| double\* |flat\_Gamy |  bar Gamma\_uy\_yy |
| double\* |flat\_Gamz |  bar Gamma\_uz\_zz |
| double\* |flat\_dGamx |  bar delG\_x\_ux\_xx |
| double\* |flat\_dGamy |  bar delG\_y\_uy\_yy |
| double\* |flat\_dGamz |  bar delG\_z\_uz\_zz |

### constraints and output

|type|name|description|
|:-|:-|:-|
| double\*\*\*\* |con | for constraints |
| double\*\*\*\* |outv | for outputs |

- constraints

|index|description|
|:-|:-|
|0|normalized Hamiltonian constraint|
|1|Hamiltonian constraint|
|2|$x$ component of normalized Momemtum constraint|
|3|$x$ component of Momemtum constraint|
|4|$y$ component of normalized Momemtum constraint|
|5|$y$ component of Momemtum constraint|
|6|$z$ component of normalized Momemtum constraint|
|7|$z$ component of Momemtum constraint|
|8|$\Gamma^x-D\gamma^x$|
|9|$\Gamma^y-D\gamma^y$|
|10|$\Gamma^z-D\gamma^z$|


## Fmv0 :: Functions

- These define functions in the class.

### Constructor and Destructor

`Fmv0(int tabs,int jupper,int jlower,int kupper,int klower,int lupper,int llower, double xupper,double xlower,double yupper,double ylower,double zupper,double zlower,double am,bool fld, bool scl, bool cuev)`

|input|setting variable in the class|description|
|:-|:-|:-|
| tabs | tab | tab for refinement boundary |
| jupper | jui | maximum grid number to evolve for $x$ |
| jlower | jli | minimum grid number to evolve for $x$ |
| kupper | jui | maximum grid number to evolve for $y$ |
| klower | jli | minimum grid number to evolve for $y$ |
| lupper | jui | maximum grid number to evolve for $z$ |
| llower | jli | minimum grid number to evolve for $z$ |
| xupper | xu | maximum of coordinate length for $x$|
| xlower | xl | minimum of coordinate length for $x$|
| yupper | yu | maximum of coordinate length for $y$|
| ylower | yl | minimum of coordinate length for $y$|
| zupper | zu | maximum of coordinate length for $z$|
| zlower | zl | minimum of coordinate length for $z$|
| am | amp | amplitude of inhomogeneous grid |
| fld | fluidevo | on/off switch for fluid evolution |
| scl | scalarevo | on/off switch for scalar evolution |
| cuev | curveval |  on/off switch for curvature evaluation |

`~Fmv0()`


### GET functions

- These functions simply return the value of corresponding protected variables in the class.

|type|name|input|output: the corresponding variable in the class|
|:-|:-|:-|:-|
| bool | get\_fluidevo()  |no|fluidevo|
| bool | get\_scalarevo()  |no|scalarevo|
| bool | get\_curveval()  |no|curveval|
| bool | get\_hform()  |no|hform|
| bool | get\_exc()  |no|exc|
| bool | get\_mrf()  |no|mrf|
| int |get\_jmax()  |no|jmax|
| int |get\_jmin()  |no|jmin|
| int |get\_kmax()  |no|kmax|
| int |get\_kmin()  |no|kmin|
| int |get\_lmax()  |no|lmax|
| int |get\_lmin()  |no|lmin|
| int |get\_jui()  |no|jui|
| int |get\_jli()  |no|jli|
| int |get\_kui()  |no|kui|
| int |get\_kli()  |no|kli|
| int |get\_lui()  |no|lui|
| int |get\_lli()  |no|lli|
| int |get\_nx()  |no|nx|
| int |get\_ny()  |no|ny|
| int |get\_nz()  |no|nz|
| int |get\_jhm()  |no|jhm|
| int |get\_khm()  |no|khm|
| int |get\_lhm()  |no|lhm|
| int |get\_jmm()  |no|jmm|
| int |get\_kmm()  |no|kmm|
| int |get\_lmm()  |no|lmm|
| int |get\_jkm()  |no|jkm|
| int |get\_kkm()  |no|kkm|
| int |get\_lkm()  |no|lkm|
| int |get\_jwm()  |no|jwm|
| int |get\_kwm()  |no|kwm|
| int |get\_lwm()  |no|lwm|
| int |get\_exg()  |no|exg|
| int |get\_layn()  |no|layn|
| int |get\_jjmin()  |no|jjmin|
| int |get\_kkmin()  |no|kkmin|
| int |get\_llmin()  |no|llmin|
| double |get\_t()  |no|t|
| double |get\_dt()  |no|dt|
| double |get\_dt0()  |no|dt0|
| double |get\_dtp()  |no|dtp|
| double |get\_dtpp()  |no|dtpp|
| double |get\_tmax()  |no|tmax|
| double |get\_cfl()  |no|cfl|
| double |get\_dx()  |no|dx|
| double |get\_dy()  |no|dy|
| double |get\_dz()  |no|dz|
| double |get\_dvol()  |no|dvol|
| double |get\_dxi()  |no|dxi|
| double |get\_dyi()  |no|dyi|
| double |get\_dzi()  |no|dzi|
| double |get\_dxi2()  |no|dxi2|
| double |get\_dyi2()  |no|dyi2|
| double |get\_dzi2()  |no|dzi2|
| double |get\_dxi4()  |no|dxi4|
| double |get\_dyi4()  |no|dyi4|
| double |get\_dzi4()  |no|dzi4|
| double |get\_xu()  |no|xu|
| double |get\_xl()  |no|xl|
| double |get\_yu()  |no|yu|
| double |get\_yl()  |no|yl|
| double |get\_zu()  |no|zu|
| double |get\_zl()  |no|zl|
| double |get\_ham()  |no|ham|
| double |get\_hammax()  |no|hammax|
| double |get\_Kremax()  |no|Kremax|
| double |get\_Weylmax()  |no|Weylmax|
| double |get\_mom()  |no|mom|
| double |get\_mommax()  |no|mommax|
| double |get\_etaa()  |no|etaa|
| double |get\_etab()  |no|etab|
| double |get\_etabb()  |no|etabb|
| double |get\_lambda()  |no|lambda|
| double |get\_tini()  |no|tini|
| double |get\_KOep()  |no|K0ep|
| double |get\_Mkap()  |no|kap\_MUSCL|
| double |get\_b()  |no|b\_minmod|
| double |get\_Hb()  |no|Hb|
| double |get\_fluidw()  |no|fluidw|
| double |get\_scalarm()  |no|scalarm|
| int |get\_bflag(int l,int k,int j)  |j,k,l:grid number for $x,y,z$|bflag at j,k,l|
| int |get\_hflag(int l,int k,int j)  |j,k,l:grid number for $x,y,z$|hflag at j,k,l|
| int |get\_fmrflag(int l,int k,int j)  |j,k,l:grid number for $x,y,z$|fmrflag at j,k,l|
| double |get\_x(int j)  |j:grid number for $x$|x at j|
| double |get\_y(int k)  |k:grid number for $y$|y at k|
| double |get\_z(int l)  |l:grid number for $z$|z at l|
| double |get\_bv(int l,int k,int j,int i)  |i:number of dynamical variables, j,k,l:grid number for $x,y,z$|bv[i] at j,k,l|
| double |get\_dbv(int l,int k,int j,int i)  |i:number of dynamical fluxes, j,k,l:grid number for $x,y,z$|dbv[i] at j,k,l|
| double |get\_bv0(int l,int k,int j,int i)  |i:number of dynamical variables, j,k,l:grid number for $x,y,z$|bv0[i] at j,k,l|
| double |get\_bv1(int l,int k,int j,int i)  |i:number of dynamical variables, j,k,l:grid number for $x,y,z$|bv0[i] at j,k,l|
| double |get\_bvr(int l,int k,int j,int i)  |i:number of dynamical variables, j,k,l:grid number for $x,y,z$|bvr[i] at j,k,l|
| double |get\_con(int l,int k,int j,int i)  |i:number of constraints, j,k,l:grid number for $x,y,z$|con[i] at j,k,l|
| double |get\_flat\_df2x(int j)  |j:grid number for $x$|flat\_df2x at j|
| double |get\_flat\_df2y(int k)  |k:grid number for $y$|flat\_df2y at k|
| double |get\_flat\_df2z(int l)  |l:grid number for $z$|flat\_df2z at l|
| double |get\_flat\_Gamx(int j)  |j:grid number for $x$|flat\_Gamx at j|
| double |get\_flat\_Gamy(int k)  |k:grid number for $y$|flat\_Gamy at k|
| double |get\_flat\_Gamz(int l)  |l:grid number for $z$|flat\_Gamz at l|
| double |get\_flat\_dGamx(int j)  |j:grid number for $x$|flat\_dGamx at j|
| double |get\_flat\_dGamy(int k)  |k:grid number for $y$|flat\_dGamy at k|
| double |get\_flat\_dGamz(int l)  |l:grid number for $z$|flat\_dGamz at l|
| double |get\_outv(int l,int k,int j,int i)  |i:number of outputs, j,k,l:grid number for $x,y,z$|outv[i] at j,k,l|
| double |get\_psi(int l,int k,int j)  |j,k,l:grid number for $x,y,z$|psi at j,k,l|
| double |get\_primv(int l,int k,int j,int i)  |i:number of primitive variables, j,k,l:grid number for $x,y,z$|primv[i] at j,k,l|
| double |get\_flux\_x(int l,int k,int j,int i)  |i:number of fluxes in $x$, j,k,l:grid number for $x,y,z$|flux\_x[i] at j,k,l|
| double |get\_flux\_y(int l,int k,int j,int i)  |i:number of fluxes in $y$, j,k,l:grid number for $x,y,z$|flux\_y[i] at j,k,l|
| double |get\_flux\_z(int l,int k,int j,int i)  |i:number of fluxes in $z$, j,k,l:grid number for $x,y,z$|flux\_z[i] at j,k,l|
| double\*\*\* | get\_bv(int i)  | i:number of dynamical variables| pointer to bv[i] |
| double\*\*\* | get\_dbv(int i)  | i:number of dynamical variables| pointer to dbv[i] |
| double\*\*\* | get\_bv0(int i)  | i:number of dynamical variables| pointer to bv0[i] |
| double\*\*\* | get\_bv1(int i)  | i:number of dynamical variables| pointer to bv1[i] |
| double\*\*\* | get\_bvr(int i)  | i:number of dynamical variables| pointer to bvr[i] |

- The following get functions return calculated values from protected variables in the class as derivative or interpolation.

|type|name|input|output|
|:-|:-|:-|:-|
| double |get\_f\_x(int l,int k,int j,int i) |i:number of variables, j,k,l:grid number for $x,y,z$|derivative of bv[i] with respect to $x$ at j,k,l|
| double |get\_f\_y(int l,int k,int j,int i) |i:number of variables, j,k,l:grid number for $x,y,z$|derivative of bv[i] with respect to $y$ at j,k,l|
| double |get\_f\_z(int l,int k,int j,int i) |i:number of variables, j,k,l:grid number for $x,y,z$|derivative of bv[i] with respect to $z$ at j,k,l|
| double |get\_f\_xx(int l,int k,int j,int i) |i:number of variables, j,k,l:grid number for $x,y,z$|second derivative of bv[i] with respect to $x$ at j,k,l|
| double |get\_f\_yy(int l,int k,int j,int i) |i:number of variables, j,k,l:grid number for $x,y,z$|second derivative of bv[i] with respect to $y$ at j,k,l|
| double |get\_f\_zz(int l,int k,int j,int i) |i:number of variables, j,k,l:grid number for $x,y,z$|second derivative of bv[i] with respect to $z$ at j,k,l|
| double |get\_f\_xy(int l,int k,int j,int i) |i:number of variables, j,k,l:grid number for $x,y,z$|second derivative of bv[i] with respect to $x$ and $y$ at j,k,l|
| double |get\_f\_xz(int l,int k,int j,int i) |i:number of variables, j,k,l:grid number for $x,y,z$|second derivative of bv[i] with respect to $x$ and $z$ at j,k,l|
| double |get\_f\_yz(int l,int k,int j,int i) |i:number of variables, j,k,l:grid number for $x,y,z$|second derivative of bv[i] with respect to $y$ and $z$ at j,k,l|
| double |get\_ipol\_x\_lower\_mid(int l,int k,int j,int i) |i:number of variables, j,k,l:grid number for $x,y,z$|value of bv[i] interpolated in $x$|
| double |get\_ipol\_y\_lower\_mid(int l,int k,int j,int i) |i:number of variables, j,k,l:grid number for $x,y,z$|value of bv[i] interpolated in $y$|
| double |get\_ipol\_z\_lower\_mid(int l,int k,int j,int i) |i:number of variables, j,k,l:grid number for $x,y,z$|value of bv[i] interpolated in $z$|
| double |get\_2ndf\_x(int l,int k,int j,int i) |i:number of variables, j,k,l:grid number for $x,y,z$|lower-order derivative of bv[i] with respect to $x$ at j,k,l|
| double |get\_2ndf\_y(int l,int k,int j,int i) |i:number of variables, j,k,l:grid number for $x,y,z$|lower-order derivative of bv[i] with respect to $y$ at j,k,l|
| double |get\_2ndf\_z(int l,int k,int j,int i) |i:number of variables, j,k,l:grid number for $x,y,z$|lower-order derivative of bv[i] with respect to $z$ at j,k,l|
| double |get\_2ndf\_xx(int l,int k,int j,int i) |i:number of variables, j,k,l:grid number for $x,y,z$|lower-order second derivative of bv[i] with respect to $x$ at j,k,l|
| double |get\_2ndf\_yy(int l,int k,int j,int i) |i:number of variables, j,k,l:grid number for $x,y,z$|lower-order second derivative of bv[i] with respect to $y$ at j,k,l|
| double |get\_2ndf\_zz(int l,int k,int j,int i) |i:number of variables, j,k,l:grid number for $x,y,z$|lower-order second derivative of bv[i] with respect to $z$ at j,k,l|
| double |get\_2ndf\_xy(int l,int k,int j,int i) |i:number of variables, j,k,l:grid number for $x,y,z$|lower-order second derivative of bv[i] with respect to $x$ and $y$ at j,k,l|
| double |get\_2ndf\_xz(int l,int k,int j,int i) |i:number of variables, j,k,l:grid number for $x,y,z$|lower-order second derivative of bv[i] with respect to $x$ and $z$ at j,k,l|
| double |get\_2ndf\_yz(int l,int k,int j,int i) |i:number of variables, j,k,l:grid number for $x,y,z$|lower-order second derivative of bv[i] with respect to $y$ and $z$ at j,k,l|


### SET functions

- These functions set the value of protected variables in the class.

|type|name|input|change the corresponding variable in the class|
|:-|:-|:-|:-|
| void |set\_fluidevo(bool f) | f:fluid evolution switch  | fluidevo |
| void |set\_scalarevo(bool s) | s:scalar evolution switch  | scalarevo |
| void |set\_t(double time) | time:physical time | t |
| void |set\_dt(double time) | time:time interval | dt |
| void |set\_dt0(double time) | time:time interval at previous step | dt0 |
| void |set\_dtp(double time) | time:time interval at two steps before | dtp |
| void |set\_dtpp(double time) | time:time interval at three steps before | dtpp |
| void |set\_tmax(double time) | time:maximum time | tmax |
| void |set\_cfl(double c) | c:CFL condition number | cfl |
| void |set\_etaa(double e) | e:parameter for gauge evolution | etaa |
| void |set\_etab(double e) | e:parameter for gauge evolution | etab |
| void |set\_etabb(double e) | e:parameter for gauge evolution | etabb |
| void |set\_lambda(double l) | l:cosmological constant | lambda |
| void |set\_Hb(double hb) | hb:initial Hubble | Hb |
| void |set\_tini(double t) | t:initial physical time | tini |
| void |set\_KOep(double l) | l:parameter for Kreiss-Oliger dissipation | K0ep |
| void |set\_exg(int eg) | eg:number of excision grid | exg |
| void |set\_amp(double a) | a:amplitude of inhomogeneous grid | amp |
| void |set\_fluidw(double fw) | fw:fluid EOS parameter | fluidw |
| void |set\_scalarm(double sm) | sm:scalar field mass parameter | scalarm |
| void |set\_Mkap(double k) | k:MUSCL parameter | kap_MUSCL |
| void |set\_b(double b) | b:MUSCL parameter | b\_minmid |
| void |set\_exc(bool e) | e:excision switch | exc |
| void |set\_mrf(bool s) | s:mesh refinement switch | mrf |
| void |set\_jjmin(int jjj) | jjj:minimum j for constraint check | jjmin |
| void |set\_kkmin(int kkk) | kkk:minimum k for constraint check | kkmin |
| void |set\_llmin(int lll) | lll:minimum l for constraint check | llmin |
| void |set\_fmrregion(int lmi,int lma,int kmi,int kma,int jmi,int jma) | jmi,jma: minimum and maximum grid points for $x$, kmi,kma: minimum and maximum grid points for $y$, lmi,lma: minimum and maximum grid points for $z$ | fmrflag in $lmi\le l \le lma, kmi\le k\le kma, jmi\le j\le jma$ to $1$ | 


|type|name|input|return the corresponding variable in the class|
|:-|:-|:-|:-|
| int&| set\_bflag(int l,int k,int j) | j,k,l:grid number for $x,y,z$ | bflag at j,k,l |
| int&| set\_hflag(int l,int k,int j) | j,k,l:grid number for $x,y,z$ | hflag at j,k,l |
| int&| set\_fmrflag(int l,int k,int j) | j,k,l:grid number for $x,y,z$ | fmrflag at j,k,l |
| double&| set\_bv(int l,int k,int j,int i) | i:number of dynamical variables, j,k,l:grid number for $x,y,z$| bv[i] at j,k,l | bv[i] at j,k,l |
| double&| set\_dbv(int l,int k,int j,int i) | i:number of dynamical variables, j,k,l:grid number for $x,y,z$| bv[i] at j,k,l | bv[i] at j,k,l |
| double&| set\_bv0(int l,int k,int j,int i) | i:number of dynamical variables, j,k,l:grid number for $x,y,z$| bv[i] at j,k,l | bv0[i] at j,k,l |
| double&| set\_bv1(int l,int k,int j,int i) | i:number of dynamical variables, j,k,l:grid number for $x,y,z$| bv[i] at j,k,l | bv1[i] at j,k,l |
| double&| set\_bvr(int l,int k,int j,int i) | i:number of dynamical variables, j,k,l:grid number for $x,y,z$| bv[i] at j,k,l | bvr[i] at j,k,l |
| double&| set\_con(int l,int k,int j,int i) | i:number of diagnostics, j,k,l:grid number for $x,y,z$| con[i] at j,k,l |
| double&| set\_flat\_df2x(int j) | j:grid number for $x$ | flat\_df2x |
| double&| set\_flat\_df2y(int k) | k:grid number for $y$ | flat\_df2y |
| double&| set\_flat\_df2z(int l) | l:grid number for $z$ | flat\_df2z |
| double&| set\_flat\_Gamx(int j) | j:grid number for $x$ | flat\_Gamx |
| double&| set\_flat\_Gamy(int k) | k:grid number for $y$ | flat\_Gamy |
| double&| set\_flat\_Gamz(int l) | l:grid number for $z$ | flat\_Gamz |
| double&| set\_flat\_dGamx(int j) | j:grid number for $x$ | flat\_dGamx |
| double&| set\_flat\_dGamy(int k) | k:grid number for $y$ | flat\_dGamy |
| double&| set\_flat\_dGamz(int l) | l:grid number for $z$ | flat\_dGamz |
| double&| set\_outv(int l,int k,int j,int i) | i:number of outputs, j,k,l:grid number for $x,y,z$| outv[i] at j,k,l |
| double&| set\_primv(int l,int k,int j,int i) | i:number of primitive variables, j,k,l:grid number for $x,y,z$| primv[i] at j,k,l |
| double&| set\_flux\_x(int l,int k,int j,int i) | i:number of fluxes, j,k,l:grid number for $x,y,z$ | flux\_x[i] at j,k,l |
| double&| set\_flux\_y(int l,int k,int j,int i) | i:number of fluxes, j,k,l:grid number for $x,y,z$ | flux\_y[i] at j,k,l |
| double&| set\_flux\_z(int l,int k,int j,int i) | i:number of fluxes, j,k,l:grid number for $x,y,z$ | flux\_z[i] at j,k,l |
| double\*\*\*| set\_bv(int i) | i:number of dynamical variables | pointer to bv[i] |
| double\*\*\*| set\_dbv(int i) | i:number of dynamical variables | pointer to dbv[i] |
| double\*\*\*| set\_bv0(int i) | i:number of dynamical variables | pointer to bv0[i] |
| double\*\*\*| set\_bv1(int i) | i:number of dynamical variables | pointer to bv1[i] |
| double\*\*\*| set\_bvr(int i) | i:number of dynamical variables | pointer to bvr[i] |
| double&| set\_psi(int l,int k,int j) | j,k,l:grid number for $x,y,z$ | psi at j,k,l |


- The following functions are used for initializing values as zero or unity.

|type|name|variables to set zero|
|:-|:-|:-|
| void |set_zero_all() | bv, dbv, bv0, bv1, con, outv, flat\_df2x, flat\_df2y, flat\_df2z, flat\_Gamx, flat\_Gamy, flat\_Gamz, flat\_dGamx, flat\_dGamy, flat\_dGamz, psi, primv, flux\_x, flux\_y, flux\_z |
| void |set_zero_all_exc() | dbv, con, outv inside excision region |
| void |set_zero_primv() | primv |
| void |set_zero() | bv |
| void |set_zero_0() | bv0 |
| void |set_zero_1() | bv1 |
| void |set_zero_d() | dbv |
| void |set_zero_r() | bvr |
| void |set_bflag_zero() | bflag |
| void |set_hflag_zero() | hflag |
| void |set_fmrflag_zero() | fmrflag |


### UPDATE functions

- These functions are used to evolve the variables in the three dimensional box.

|type|name|description|
|:-|:-|:-|
| void |setv0() | copying bv to bv0 |
| void |set01() | copying bv0 to bv1 |
| void |set0v()  | copying bv0 to bv |
| void |runge_kutta(double dt) | adding dbv\*dt into bvr |
| void |new_bv(double dt) | making bv by adding dbv\*dt to bv0 |
| void |new_bv4() | making bv by adding bvr to bv0 |
| void |set_psi() | setting values of bv[13] to psi |
| void |set_excflags_square() | setting bflag to detect the inside of black hole |


### ERROR check functions

- These are functions for physically checking the correctness of caluculation.

|type|name|description|
|:-|:-|:-|
| void |check_const() |Hamiltonian and Momentum constraints to output files |
| void |check_Kremax() |maximum of Kretchmann invariant to output file |
| void |check_Weylmax() |maximum of Weyl invariant to output file |

###  Functions for fluid evolution

- These are used to calculate the fluid flux in the evolution.

|type|name|input|output|
|:-|:-|:-|:-|
| double |pres(double rho)  | rho:density | pressure given by equation of state |
| double |dpres(double rho)  | rho:density | derivative of pressure with respect to density |

|type|name|input|output|
|:-|:-|:-|:-|
| double |minmod(double a,double b) | a,b:fluid flux | flux determined by minmod function |
| double |sign(double A) | A:fluid flux | sign of A |

|type|name|input|output|
|:-|:-|:-|:-|
| void |get_rhoGam(double Ene,double& S,double& rho,double& Gam)| Ene:energy, S:momemtum density squared, rho:density, Gam:Lorentz factor| calculation of rho and Gam from Ene and S |
| void |dyntoprim() | no | setting primitive variables by dynamical variables |


###  Interpolation function

- These calculate the interpolated value at some grid point using nearby values.

|type|name|input|output|
|:-|:-|:-|:-|
| double |ipol( double &rr,double *xx,double *yy,int order )  | rr:position, xx:position at grid points, yy:variables at grid points, order:order of interpolation| interpolated value |
| double |bv\_ipol(int jc,int kc,int lc,double xc,double yc,double zc,int order,int number) |jc,kc,lc:nearest grid number, xc,yc,zc:coordinate values, order:order of interpolation, number:variable number | interpolated value of bv[number] |
| double |bv0\_ipol(int jc,int kc,int lc,double xc,double yc,double zc,int order,int number)  |jc,kc,lc:nearest grid number, xc,yc,zc:coordinate values, order:order of interpolation, number:variable number | interpolated value of bv0[number] |
| double |bv1\_ipol(int jc,int kc,int lc,double xc,double yc,double zc,int order,int number)  |jc,kc,lc:nearest grid number, xc,yc,zc:coordinate values, order:order of interpolation, number:variable number | interpolated value of bv1[number] |
| double |bv0\_ipol\_diff\_x(int jc,int kc,int lc,double xc,double yc,double zc,double facx,double qh,int order,int number)  | jc,kc,lc:nearest grid number, xc,yc,zc:coordinate values at point, facx:deviation from nearest grid x, qh:variable at point, order:order of interpolation, number:variable number | derivative of bv0[number] with respect to $x$ at point |
| double |bv0\_ipol\_diff\_y(int jc,int kc,int lc,double xc,double yc,double zc,double facy,double qh,int order,int number)  | jc,kc,lc:nearest grid number, xc,yc,zc:coordinate values at point, facx:deviation from nearest grid x, qh:variable at point, order:order of interpolation, number:variable number | derivative of bv0[number] with respect to $y$ at point |
| double |bv0\_ipol\_diff\_z(int jc,int kc,int lc,double xc,double yc,double zc,double facz,double qh,int order,int number)  | jc,kc,lc:nearest grid number, xc,yc,zc:coordinate values at point, facx:deviation from nearest grid x, qh:variable at point, order:order of interpolation, number:variable number | derivative of bv0[number] with respect to $z$ at point |
| double |bv\_ipol\_diff\_x(int jc,int kc,int lc,double xc,double yc,double zc,double facx,double qh,int order,int number)  | jc,kc,lc:nearest grid number, xc,yc,zc:coordinate values at point, facx:deviation from nearest grid x, qh:variable at point, order:order of interpolation, number:variable number | derivative of bv[number] with respect to $x$ at point |
| double |bv\_ipol\_diff\_y(int jc,int kc,int lc,double xc,double yc,double zc,double facy,double qh,int order,int number)  | jc,kc,lc:nearest grid number, xc,yc,zc:coordinate values at point, facx:deviation from nearest grid x, qh:variable at point, order:order of interpolation, number:variable number | derivative of bv[number] with respect to $y$ at point |
| double |bv\_ipol\_diff\_z(int jc,int kc,int lc,double xc,double yc,double zc,double facz,double qh,int order,int number)  | jc,kc,lc:nearest grid number, xc,yc,zc:coordinate values at point, facx:deviation from nearest grid x, qh:variable at point, order:order of interpolation, number:variable number | derivative of bv[number] with respect to $z$ at point |


### BSSN functions

- These functions are for evaluating the flux in the Einstein equation in the BSSN formulation.

|type|name|input|description|
|:-|:-|:-|:-|
| void |BSSN\_adv() | no | setting advection term only to dbv associated with shift vector |
| void |BSSN(int itype) | no | setting fluxes to dbv for dynamical evolution |
| void |enforce\_const() | no | setting the determinant of $\gamma_{ij}$ to be unity and the trace of $A_{ij}$ to be zero |
| void |enforce\_const\_gp(int l,int k,int j) |j,k,l: grid number for $x,y,z$ | reset $\gamma_{ij}$ and $A_{ij}$ at j,k,l |
| void |KOdiss() | no | setting Kreiss-Oliger dissipation term |
| void |excision() | no | setting dbv at boundary grids in the excised region |
| void |flux\_fill() | no | setting fluxes (flux\_x, flux\_y, flux\_z) for fluid |

###  BOUNDARY functions

- These functions set the values at boundaries in the three dimensional box.

|type|name|input|description|
|:-|:-|:-|:-|
| void |boundary\_quarter() | no | reflection boundary for bv, geometry and fluid (and scalar) |
| void |boundary\_d\_quarter() | no | reflection boundary for dbv, geometry and fluid (and scalar) |
| void |boundary\_quarter\_even(int i) | i:variable number | reflection boundary for bv[i] |
| void |boundary\_prim\_quarter() | no | boundary for primitive variables |
| void |boundary\_quarter\_excflags() | no | reflection boundary condition for the excised region |
| void |boundary\_quarter\_hflags() | no | reflection boundary condition for the horizon flags |
| void |boundary\_psi\_initial\_quarter() | no | boundary condition for initial psi function |
| void |boundary\_quarter\_fluid() | no | reflection boundary for fluid |
| void |boundary\_quarter\_scalar() | no | reflection boundary for scalar field|


###  Initial functions

- These functions are used for creating the initial data for numerical relativity simulations if necessary.

|type|name|input|output|
|:-|:-|:-|:-|
| double |funcf(double X)  | X:equilly-spaced coordinate | scale-up coordinate | 
| double |ifuncf(double X)  | X:scale-up coordinate | equially-spaced coordinate |
| double |df(double X)  | X:equilly-spaced coordinate | first derivative of scale-up coordinate |
| double |ddf(double X)  | X:equilly-spaced coordinate | second derivative of scale-up coordinate |
| double |dddf(double X)  | X:equilly-spaced coordinate | third derivative of scale-up coordinate |


|type|name|input|description|
|:-|:-|:-|:-|
| void |initial\_continue(ifstream& fcontinue)  | fcontinue: savedata file | restarting the simulation with fcontinue data |
| void |set\_flat() | no | setting flat spacetime for scale-up coordinate (flat\_df2\*, flat\_Gam\*, flat\_dGam\*) |
| void |set\_Gam() | no | setting initial $\Gamma^i$ for evolution |
| void |set\_enemomini() | no | setting fluid from geometrical variables by constraints |


|type|name|input|description|
|:-|:-|:-|:-|
| void |initial\_params(double cfli,double etaai,double etabi,double etabbi,double lambdai,double dt0i,double dtpi,double dtppi,double ti,double tinii,double Hbi,double KOepi,int exgi,double fluidwi,double scalarmi,double kap\_MUSCLi,double b\_minmodi)  |cfli:CFL parameter, etaai,etabi,etabbi:gauge parameters, lambdai:cosmological constant, dt0i,dtpi,dtppi,ti,tinii:initial time, Hbi:initial Hubble parameter, KOepi:Kreiss-Oliger dissipation coefficient, exgi:excision grid number, fluidwi:fluid EOS parameter, scalarmi: scalar field mass parameter, kap\_MUSCLi,b\_minmodi:parameters for MUSCL interpolation | setting initial parameters |


###  OUTPUT functions

- These functions are used for printing out field values.

|type|name|input|description|
|:-|:-|:-|:-|
| void |print\_x(ofstream& fn, int k,int l) | fn:output file, k,l:grid numbers for $y$ and $z$ | print out variables in x to fn | 
| void |print\_y(ofstream& fn, int j,int l) | fn:output file, j,l:grid numbers for $x$ and $z$ | print out variables in y to fn | 
| void |print\_z(ofstream& fn, int j,int k) | fn:output file, j,k:grid numbers for $x$ and $y$ | print out variables in z to fn | 
| void |print\_xy(ofstream& fn, int l) | fn:output file, l:grid number for $z$ | print out variables in xy-plane to fn | 
| void |print\_xz(ofstream& fn, int k) | fn:output file, k:grid number for $y$ | print out variables in xz-plane to fn | 
| void |print\_yz(ofstream& fn, int j) | fn:output file, j:grid number for $x$ | print out variables in yz-plane to fn | 
| void |print\_Kremax(ofstream& fout) | fout:output file | printing curvature invariants |
| void |print\_const(ofstream& fout) | fout:output file | printing constraints |
| void |print\_all(ofstream& fout) | fout:output file | printing all variables |
| void |print\_3d(ofstream& fout) |fout:output file | output for 3D animation |



###  Potential function

- These define the potential of the scalar field.

|type|name|input|output|
|:-|:-|:-|:-|
| double |funcV(double p) |p:value of scalar field| potential of massive scalar field |
| double |funcdV(double p) |p:value of scalar field| derivative of potential |

