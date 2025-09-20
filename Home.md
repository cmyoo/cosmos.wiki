### Welcome to the cosmos wiki!

COSMOS is an open-source code for numerical relativity specialized for PBH formation based on the BSSN formalism [\[1,2\]](#ref-1). 
It is originally translated from SACRA code [\[3\]](#ref-3) into C++.

<!-- Please visit [https://sites.google.com/view/cosmoscode/](https://sites.google.com/view/cosmoscode/) for a list of publications using COSMOS. -->

### How to make your new project?
- There are only three steps to start the simplest project written in [Getting Started](Getting-Started).
- After checking out the simplest case, please see some actual [Examples](Examples).


### COSMOS for 3+1 dim simulations 
* https://github.com/cmyoo/cosmos 
* Perfect fluid with linear equation of states & massless scalar field
* Non-Cartesian scale-up coordinates
* Fixed mesh refinement
* OpenMP parallelization 

### COSMOS-S for 1+1 spherical simulations
* https://github.com/cmyoo/cosmos-s 
* Derived from COSMOS with the CARTOON method (all items listed above are inherited)

### Samples for test runs in COSMOS (3+1-dimensional simulation)

* [Evolution of a single-mode perturbation](Evolution-of-a-single-mode-perturbation)
* [Adiabatic spherically symmetric initial fluctuation](Adiabatic-spherically-symmetric-initial-fluctuation)
* [Spherically symmetric iso-curvature](https://github.com/cmyoo/cosmos/wiki/Spherically-symmetric-isocurvature)

### References

<a id="ref-1"></a>[1]:
M. Shibata and T. Nakamura, Phys. Rev. D 52, 5428 (1995), Evolution of three-dimensional
gravitational waves: Harmonic slicing case.

<a id="ref-2"></a>[2]:
T. W. Baumgarte and S. L. Shapiro, Phys. Rev. D 59, 024007 (1998), arXiv:gr-qc/9810065,
On the numerical integration of Einstein’s field equations.

<a id="ref-3"></a>[3]:
T. Yamamoto, M. Shibata, K. Taniguchi, Phys.Rev.D 78 (2008), 064054, Simulating coalescing compact binaries by a new code SACRA

