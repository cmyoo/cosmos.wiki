# COSMOS :: Class description for Fmv

- This class is inherited from Fmv0.  Note that this class is used as a controller for other Fixed Mesh Refinement variables.


## Fmv :: Functions

### Constructor and Destructor

`Fmv(int tabs,int jupper,int jlower,int kupper,int klower,int lupper,int llower, double xupper,double xlower,double yupper,double ylower,double zupper,double zlower,double am,bool fld, bool scl, bool cuev)`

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

- In addition, the number of layer (layn) is set to be 0.

`~Fmv()`


###  BOUNDARY functions

|type|name|input|description|
|:-|:-|:-|:-|
| void |boundary_periodic() |no| periodic boundary condition |
| void |boundary_reflection() |no| reflection boundary condition for bv |
| void |boundary_d_reflection() |no| reflection boundary condition for dbv |
| void |boundary_reflection_even(int i) |
| void |boundary_prim_reflection() |
| void |boundary_reflection_hflags() |
| void |boundary_w() |
| void |boundary_psi_initial() |
| void |boundary_beta() |
| void |boundary_reflection_fluid() |
| void |boundary_reflection_scalar() |
| void |asymcond(int l,int k,int j,int i,double bgv) |
| void |boundary_asym0() |
| void |asymcond(int l,int k,int j,int i,double bgv1,double bgv,double dt,int itype) |
| void |boundary_asym(int itype) |

| void |boundary_d_gs_reflection() |

### Functions for specific initial conditions

|type|name|
|:-|:-|
| void |set_Psi_nonsph(double mu,double k,double xi2,double xi3) |
| void |set_Psi_nonsph(double mu,double k,double xi2,double xi3,double xit2,double xit3,double w) |
| void |initial_nonsph(double mu,double k,double xi2,double xi3,double xit2,double xit3,double w) |
| void |initial_nonsph(double mu,double k,double xi2,double xi3) |
|void |set_initial_scalar(double mu,double k,double xi2,double xi3) |
| void |set_initial_fluid(double mu,double k,double xi2,double xi3) |
| void |initial(double mu) |
| void |initial(double mu,double k) |
| void |set_ini_from_Psi() |
