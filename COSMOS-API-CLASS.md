# COSMOS :: Class description for Fmv0

- This class defines the structure of variables in the three dimensional box.

## Fmv0 :: Variables

### general parameters and variables

|type|name|description|
|:-|:-|:-|
| bool | fluidevo |  on/off for fluid evolution |
| bool | scalarevo |  on/off for scalar evolution |
| bool | curveval |  on/off for curvature evaluation |
| bool | hform |  horizon formation |
| bool | exc |  excision |
| bool | mrf |  mesh refinement flag |
| short int |*rotsign |  sign for y=0 boundary rotation |
| short int |*refsign |  sign for reflection boundary |
| int |tab |  tab for refinement boundary |
| int |jmax,jmin,kmax,kmin,lmax,lmin |  maximum/minimum number of grid points |
| int |jui,jli,kui,kli,lui,lli |  range to evolve |
| int |nx,ny,nz,nn,nc,nv |  number of grid points, variables and outputs  |
| int |nt |  number of energy momentum tensor |
| int |npr |  number of primitive variables of fluids |
| int |nsc,nscp |  number for scalar field and its momentum |
| int |jhm,khm,lhm |  grid point of max constraint violation |
| int |jmm,kmm,lmm |  grid point of max constraint violation |
| int |jkm,kkm,lkm |  grid point of max Kre. inv. |
| int |jwm,kwm,lwm |  grid point of max Weyl inv. |
| int |ipolo |  order of interpolation |
| int |exg |  excision grid number |
| int |layn |  layer number |
| int |jjmin |  minimum j for constraint check |
| int |kkmin |  minimum k for constraint check |
| int |llmin |  minimum l for constraint check |
| int |jjmax |  maximum j for constraint check |
| int |kkmax |  maximum k for constraint check |
| int |llmax |  maximum l for constraint check |
| double |xu,xl, yu,yl, zu,zl |  maximum/minimum of coordinate length |
| double |dx,dy,dz,dxi,dyi,dzi,dxi2,dyi2,dzi2,dvol |  grid intervals and inverse of those |
| double |dxi4,dyi4,dzi4 |  dx/12,dx/24 for convenience |
| double |dxi12,dyi12,dzi12,dxi24,dyi24,dzi24 |  dx/12,dx/24 for convenience |
| double |t,dt,dt0,dtp,dtpp |  time intervals dtp:previous dtpp:one before previous |
| double |tmax,cfl,etaa,etab,etabb |  CFL condition and gauge parameters |
| double |KOep |  Kreiss-Oliger dissipation dissipation term |
| double |amp |  amplitude of inhomogeneous grid |
| double |lambda |  cosmological constant |
| double |pi2,pi4,pi8,pi16 |  4*pi,8*pi,16*pi |


### constraints and curvature invariants

|type|name|description|
|:-|:-|:-|
| double |ham,hammax,mom,mommax |  values of constraint violation |
| double |dGam |  deviation of Gamma: constraint |
| double |dGammax |  deviation of Gamma: constraint |
| double |Kremax |  value of max Kre. inv. |
| double |Weylmax |  value of max Weyl inv. |

### fluid parameters

|type|name|description|
|:-|:-|:-|
| double |kap_MUSCL,b_minmod |  parameters for MUSCL interpolation |
| double |fluidw |  parameter for fluid EOS |

### scalar field parameters

|type|name|description|
|:-|:-|:-|
| double |scalarm |  scalar field mass parameter |


### parameters for initial data and settings

|type|name|description|
|:-|:-|:-|
| double |Hb |  initial Hubble |
| double |tini |  initial time |
| double |tk2 |  initial trK^2 |
| double |dtk |  dtrk/dt for maximal slice |
| double |boxL |  boxsize |

### coordinates and buffers

|type|name|description|
|:-|:-|:-|
| int |*ju,*jl,*ku,*kl,*lu,*ll |  from innermost grid to outermost buffer grid |
| double |*x |  coordinate x |
| double |*y |  coordinate y |
| double |*z |  coordinate z |

### boundary flags

|type|name|description|
|:-|:-|:-|
| int |***bflag |  flag used for excsion |
| int |***hflag |  horizon flag |
| int |***fmrflag |  flag for the existence of higher layer |


### dynamical variables

|type|name|description|
|:-|:-|:-|
| double |****bv |  variables (GAUGE,BSSN,fluid,[scalar]) |
| double |****dbv |  variables (GAUGE,BSSN,fluid,[scalar]) |
| double |****bv0 |  variables (previous step) |
| double |****bv1 |  variables (two steps before) |
| double |****bvr |  variables (sum for Rungekutta) |

- Dynamical variables are basically defined as four dimensional arrays, which the last three indeces are used for the three dimensional grid whereas the first index is for various variables like metric components.  The corresponding number of the first index is as follows.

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
| double |****flux_x |  deposit for x-flux at i-1/2 |
| double |****flux_y |  deposit for y-flux at i-1/2 |
| double |****flux_z |  deposit for z-flux at i-1/2 |
| double |****primv |  primitive variables of fluid |

- primitive variables of fluid

|index|0|1|2|3|4|
|-|-|-|-|-|
|variable|$\rho$|$\V^x$|$\V^y$|$\V^z$|$\epsilon$|

### temporary variable

|type|name|description|
|:-|:-|:-|
| double |***psi |  for psi in initial data setting |


### geometrical variables for inhomogeneous coordinate

|type|name|description|
|:-|:-|:-|
| double |*flat_df2x |  flat metric variables |
| double |*flat_df2y |  flat metric variables |
| double |*flat_df2z |  flat metric variables |
| double |*flat_Gamx |  bar Gamma_ux_xx |
| double |*flat_Gamy |  bar Gamma_uy_yy |
| double |*flat_Gamz |  bar Gamma_uz_zz |
| double |*flat_dGamx |  bar delG_x_ux_xx |
| double |*flat_dGamy |  bar delG_y_uy_yy |
| double |*flat_dGamz |  bar delG_z_uz_zz |

### constraints and output

|type|name|description|
|:-|:-|:-|
| double |****con |  constraints, etc... |
| double |****outv |  constraints, etc... |

- constraints

|index|description|
|-|-|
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

`~Fmv0()`


### GET functions

- These functions simply return the value of protected variables in the class.

|type|name|
|:-|:-|
| bool | get_fluidevo()  |
| bool | get_scalarevo()  |
| bool | get_hform()  |
| bool | get_exc()  |
| bool | get_mrf()  |
| int |get_jmax()  |
| int |get_jmin()  |
| int |get_kmax()  |
| int |get_kmin()  |
| int |get_lmax()  |
| int |get_lmin()  |
| int |get_jui()  |
| int |get_jli()  |
| int |get_kui()  |
| int |get_kli()  |
| int |get_lui()  |
| int |get_lli()  |
| int |get_nx()  |
| int |get_ny()  |
| int |get_nz()  |
| int |get_jhm()  |
| int |get_khm()  |
| int |get_lhm()  |
| int |get_jmm()  |
| int |get_kmm()  |
| int |get_lmm()  |
| int |get_jkm()  |
| int |get_kkm()  |
| int |get_lkm()  |
| int |get_jwm()  |
| int |get_kwm()  |
| int |get_lwm()  |
| int |get_exg()  |
| int |get_layn()  |
| int |get_jjmin()  |
| int |get_kkmin()  |
| int |get_llmin()  |
| double |get_t()  |
| double |get_dt()  |
| double |get_dt0()  |
| double |get_dtp()  |
| double |get_dtpp()  |
| double |get_tmax()  |
| double |get_cfl()  |
| double |get_dx()  |
| double |get_dy()  |
| double |get_dz()  |
| double |get_dvol()  |
| double |get_dxi()  |
| double |get_dyi()  |
| double |get_dzi()  |
| double |get_dxi2()  |
| double |get_dyi2()  |
| double |get_dzi2()  |
| double |get_dxi4()  |
| double |get_dyi4()  |
| double |get_dzi4()  |
| double |get_xu()  |
| double |get_xl()  |
| double |get_yu()  |
| double |get_yl()  |
| double |get_zu()  |
| double |get_zl()  |
| double |get_ham()  |
| double |get_hammax()  |
| double |get_Kremax()  |
| double |get_Weylmax()  |
| double |get_mom()  |
| double |get_mommax()  |
| double |get_etaa()  |
| double |get_etab()  |
| double |get_etabb()  |
| double |get_lambda()  |
| double |get_tini()  |
| double |get_KOep()  |
| double |get_Mkap()  |
| double |get_b()  |
| double |get_Hb()  |
| double |get_fluidw()  |
| double |get_scalarm()  |
| int |get_bflag(int l,int k,int j)  |
| int |get_hflag(int l,int k,int j)  |
| int |get_fmrflag(int l,int k,int j)  |
| double |get_x(int j)  |
| double |get_y(int k)  |
| double |get_z(int l)  |
| double |get_ext_x(int j)  |
| double |get_ext_y(int k)  |
| double |get_ext_z(int l)  |
| double |get_bv(int l,int k,int j,int i)  |
| double |get_dbv(int l,int k,int j,int i)  |
| double |get_bv0(int l,int k,int j,int i)  |
| double |get_bv1(int l,int k,int j,int i)  |
| double |get_bvr(int l,int k,int j,int i)  |
| double |get_con(int l,int k,int j,int i)  |
| double |get_flat_df2x(int j)  |
| double |get_flat_df2y(int k)  |
| double |get_flat_df2z(int l)  |
| double |get_flat_Gamx(int j)  |
| double |get_flat_Gamy(int k)  |
| double |get_flat_Gamz(int l)  |
| double |get_flat_dGamx(int j)  |
| double |get_flat_dGamy(int k)  |
| double |get_flat_dGamz(int l)  |
| double |get_outv(int l,int k,int j,int i)  |
| double |get_psi(int l,int k,int j)  |
| double |get_primv(int l,int k,int j,int i)  |
| double |get_flux_x(int l,int k,int j,int i)  |
| double |get_flux_y(int l,int k,int j,int i)  |
| double |get_flux_z(int l,int k,int j,int i)  |
| double*** get_bv(int i)  |
| double*** get_dbv(int i)  |
| double*** get_bv0(int i)  |
| double*** get_bv1(int i)  |
| double*** get_bvr(int i)  |

- The following get functions return calculated values from protected variables in the class as derivative and interpolation.

|type|name|
|:-|:-|
| double |get_f_x(int l,int k,int j,int i)  |
| double |get_f_y(int l,int k,int j,int i)  |
| double |get_f_z(int l,int k,int j,int i)  |
| double |get_f_xx(int l,int k,int j,int i)  |
| double |get_f_yy(int l,int k,int j,int i)  |
| double |get_f_zz(int l,int k,int j,int i)  |
| double |get_f_xy(int l,int k,int j,int i)  |
| double |get_f_xz(int l,int k,int j,int i)  |
| double |get_f_yz(int l,int k,int j,int i)  |
| double |get_ipol_x_lower_mid(int l,int k,int j,int i)  |
| double |get_ipol_y_lower_mid(int l,int k,int j,int i)  |
| double |get_ipol_z_lower_mid(int l,int k,int j,int i)  |
| double |get_2ndf_x(int l,int k,int j,int i)  |
| double |get_2ndf_y(int l,int k,int j,int i)  |
| double |get_2ndf_z(int l,int k,int j,int i)  |
| double |get_2ndf_xx(int l,int k,int j,int i)  |
| double |get_2ndf_yy(int l,int k,int j,int i)  |
| double |get_2ndf_zz(int l,int k,int j,int i)  |
| double |get_2ndf_xy(int l,int k,int j,int i)  |
| double |get_2ndf_xz(int l,int k,int j,int i)  |
| double |get_2ndf_yz(int l,int k,int j,int i)  |


### SET functions

- These functions set the value of protected variables in the class.

|type|name|
|:-|:-|
| void |set_fluidevo(bool f)  |
| void |set_scalarevo(bool s)  |
| void |set_t(double time)  |
| void |set_dt(double time)  |
| void |set_dt0(double time)  |
| void |set_dtp(double time)  |
| void |set_dtpp(double time)  |
| void |set_tmax(double time)  |
| void |set_cfl(double c)  |
| void |set_etaa(double e)  |
| void |set_etab(double e)  |
| void |set_etabb(double e)  |
| void |set_lambda(double l)  |
| void |set_Hb(double hb)  |
| void |set_tini(double t)  |
| void |set_KOep(double l)  |
| void |set_exg(int eg)  |
| void |set_amp(double a)  |
| void |set_fluidw(double fw)  |
| void |set_scalarm(double sm)  |
| void |set_Mkap(double k)  |
| void |set_b(double b)  |
| void |set_exc(bool e)  |
| void |set_mrf(bool s)  |
| void |set_jjmin(int jjj)  |
| void |set_kkmin(int kkk)  |
| void |set_llmin(int lll)  |
| int&| set_bflag(int l,int k,int j)  |
| int&| set_hflag(int l,int k,int j)  |
| int&| set_fmrflag(int l,int k,int j)  |
| void |set_fmrregion(int lmi,int lma,int kmi,int kma,int jmi,int jma) | 
| double&| set_bv(int l,int k,int j,int i)  |
| double&| set_dbv(int l,int k,int j,int i)  |
| double&| set_bv0(int l,int k,int j,int i)  |
| double&| set_bv1(int l,int k,int j,int i)  |
| double&| set_bvr(int l,int k,int j,int i)  |
| double&| set_con(int l,int k,int j,int i)  |
| double&| set_flat_df2x(int j)  |
| double&| set_flat_df2y(int k)  |
| double&| set_flat_df2z(int l)  |
| double&| set_flat_Gamx(int j)  |
| double&| set_flat_Gamy(int k)  |
| double&| set_flat_Gamz(int l)  |
| double&| set_flat_dGamx(int j)  |
| double&| set_flat_dGamy(int k)  |
| double&| set_flat_dGamz(int l)  |
| double&| set_outv(int l,int k,int j,int i)  |
| double&| set_primv(int l,int k,int j,int i)  |
| double&| set_flux_x(int l,int k,int j,int i)  |
| double&| set_flux_y(int l,int k,int j,int i)  |
| double&| set_flux_z(int l,int k,int j,int i)  |
| double***| set_bv(int i)  |
| double***| set_dbv(int i)  |
| double***| set_bv0(int i)  |
| double***| set_bv1(int i)  |
| double***| set_bvr(int i)  |
| double&| set_psi(int l,int k,int j)  |


- The following functions are used for initializing values as zero or unity.

|type|name|
|:-|:-|
| void |set_zero_all() |
| void |set_zero_all_exc() |
| void |set_zero_primv() |
| void |set_zero() |
| void |set_zero_0() |
| void |set_zero_1() |
| void |set_zero_d() |
| void |set_zero_r() |
| void |set_bflag_zero()  |
| void |set_hflag_zero() |
| void |set_fmrflag_zero() |


### UPDATE functions

- These functions are used to evolve the variables in the three dimensional box.

|type|name|
|:-|:-|
| void |setv0() |
| void |set01() |
| void |set0v()  |
| void |runge_kutta(double dt) |
| void |new_bv(double dt) |
| void |new_bv4() |
| void |set_psi() |


### ERROR check functions

- These are for physically checking the correctness of caluculation.

|type|name|
|:-|:-|
| void |check_const() |
| void |check_Kremax() |
| void |check_Weylmax() |
| void |set_excflags_square() |

###  Functions for fluid evolution

- These are used to calculate the fluid flux in the evolution.

|type|name|
|:-|:-|
| double |pres(double rho)  |
| double |dpres(double rho)  |
| void |get_rhoGam(double Ene,double& S,double& rho,double& Gam)|
| double |minmod(double a,double b) |
| double |sign(double A) |
| void |dyntoprim() |



###  Interpolation function

- These calculate the interpolated value at some grid point using nearby values.

|type|name|
|:-|:-|
| double |ipol( double &rr,double *xx,double *yy,int order )  |
| double |bv0_ipol(int jc,int kc,int lc,double xc,double yc,double zc,int order,int number)  |
| double |bv1_ipol(int jc,int kc,int lc,double xc,double yc,double zc,int order,int number)  |
| double |bv0_ipol_diff_x(int jc,int kc,int lc,double xc,double yc,double zc,double facx,double qh,int order,int number)  |
| double |bv0_ipol_diff_y(int jc,int kc,int lc,double xc,double yc,double zc,double facy,double qh,int order,int number)  |
| double |bv0_ipol_diff_z(int jc,int kc,int lc,double xc,double yc,double zc,double facz,double qh,int order,int number)  |
| double |bv_ipol(int jc,int kc,int lc,double xc,double yc,double zc,int order,int number) |
| double |bv_ipol_diff_x(int jc,int kc,int lc,double xc,double yc,double zc,double facx,double qh,int order,int number)  |
| double |bv_ipol_diff_y(int jc,int kc,int lc,double xc,double yc,double zc,double facy,double qh,int order,int number)  |
| double |bv_ipol_diff_z(int jc,int kc,int lc,double xc,double yc,double zc,double facz,double qh,int order,int number)  |


### BSSN functions

- These functions are for evaluating the flux in the Einstein equation in the BSSN formulation.

|type|name|
|:-|:-|
| void |BSSN_adv() |
| void |BSSN(int itype) |
| void |enforce_const() |
| void |enforce_const_gp(int l,int k,int j) |
| void |KOdiss() | 
| void |excision() |
| void |flux_fill() |


###  BOUNDARY functions

- These functions set the values at boundaries in the three dimensional box.

|type|name|
|:-|:-|
| void |boundary_quarter() |
| void |boundary_d_quarter() |
| void |boundary_quarter_even(int i) |
| void |boundary_prim_quarter() |
| void |boundary_quarter_excflags() |
| void |boundary_quarter_hflags() |
| void |boundary_psi_initial_quarter() |
| void |boundary_beta_quarter() |
| void |boundary_quarter_fluid() |
| void |boundary_quarter_scalar() |


###  Initial functions

- These functions are used for creating the initial data for numerical relativity simulations if necessary.

|type|name|
|:-|:-|
| void |initial_continue(ifstream& fcontinue)  |
| double |funcf(double X)  |
| double |ifuncf(double X)  |
| double |df(double X)  |
| double |ddf(double X)  |
| double |dddf(double X)  |
| void |set_flat()  |
| void |set_Gam()  |
| void |set_enemomini()  |


|type|name|
|:-|:-|
| void |initial_params(double cfli,double etaai,double etabi,double etabbi,double lambdai,double dt0i,double dtpi,double dtppi,double ti,double tinii,double Hbi,double KOepi,int exgi,double fluidwi,double scalarmi,double kap_MUSCLi,double b_minmodi)  |


###  OUTPUT functions

- These functions are used for printing out field values.

|type|name|
|:-|:-|
| void |print_x(ofstream& fn, int k,int l)  |
| void |print_y(ofstream& fn, int j,int l)  |
| void |print_z(ofstream& fn, int j,int k)  |
| void |print_xy(ofstream& fn, int l)  |
| void |print_xz(ofstream& fn, int k)  |
| void |print_yz(ofstream& fn, int j)  |
| void |print_Kremax(ofstream& fout)  |
| void |print_const(ofstream& fout)  |
| void |print_all(ofstream& fout)  |
| void |print_3d(ofstream& fout)  |



###  Potential function

- These define the potential of the scalar field.

|type|name|
|:-|:-|
| double |funcV(double p) |
| double |funcdV(double p) |



# COSMOS :: Class description for Fmv

- This class is inherited from Fmv0.

## Fmv :: Functions

### Constructor and Destructor

- Fmv(int tabs,int jupper,int jlower,int kupper,int klower,int lupper,int llower, double xupper,double xlower,double yupper,double ylower,double zupper,double zlower,double am,bool fld, bool scl, bool cuev)

- ~Fmv()

###  BOUNDARY functions

|type|name|
|:-|:-|
| void |boundary_periodic()  |
| void |boundary_reflection()  |
| void |boundary_d_reflection()  |
| void |boundary_d_gs_reflection()  |
| void |boundary_reflection_even(int i)  |
| void |boundary_prim_reflection()  |
| void |boundary_reflection_hflags()  |
| void |boundary_w()  |
| void |boundary_psi_initial()  |
| void |boundary_beta()  |
| void |boundary_reflection_fluid()  |
| void |boundary_reflection_scalar()  |
| void |asymcond(int l,int k,int j,int i,double bgv)  |
| void |boundary_asym0()  |
| void |asymcond(int l,int k,int j,int i,double bgv1,double bgv,double dt,int itype)  |
| void |boundary_asym(int itype)  |


### Functions for specific initial conditions

|type|name|
|:-|:-|
| void |set_Psi_nonsph(double mu,double k,double xi2,double xi3)  |
| void |set_Psi_nonsph(double mu,double k,double xi2,double xi3,double xit2,double xit3,double w)  |
| void |initial_nonsph(double mu,double k,double xi2,double xi3,double xit2,double xit3,double w)  |
| void |initial_nonsph(double mu,double k,double xi2,double xi3) |
|void |set_initial_scalar(double mu,double k,double xi2,double xi3)|
| void |set_initial_fluid(double mu,double k,double xi2,double xi3)|
| void |initial(double mu)  |
| void |initial(double mu,double k)  |
| void |set_ini_from_Psi()  |


# COSMOS :: Class description for Fmv1

- This class is used for mesh refinement grids, which is also inherited from Fmv0.

## Fmv1 :: Functions

### Constructor and Destructor

- Fmv1(int tabs,int jupper,int jlower,int kupper,int klower,int lupper,int llower, double xupper,double xlower,double yupper,double ylower,double zupper,double zlower,double am, bool fld, bool scl, bool cuev, Fmv0* lolay)

- ~Fmv1()

### GET functions

|type|name|
|:-|:-|
| int |get_ljli()  |
| int |get_lkli()  |
| int |get_llli()  |

### SET functions

|type|name|
|:-|:-|
| void |set_ljli(int p) |
| void |set_lkli(int p) |
| void |set_llli(int p) |
| void |set_ulay(Fmv1* uplay) |
| void |set_boundary(int btype,int mm) |
| void |set_fmr_initial() |


### Functions for evolution

| void |evolve() |
| void |refine_llay() |
| void |onestep(int btype) |
| void |tstep_ipol(int l,int k,int j,int ll, int |kk, int |jj, int |i,double aa,double bb,double cc) |
