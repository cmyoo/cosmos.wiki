### Welcome to the cosmos wiki!

COSMOS [\[1,2\]](#ref-1) is an open-source code for numerical relativity specialized for PBH formation based on the BSSN formalism [\[3,4\]](#ref-3). 
It is originally translated from SACRA code [\[5\]](#ref-5) into C++.

### What can we do using COSMOS? 
* https://github.com/cmyoo/cosmos 
* Perfect fluid with linear equation of states & massless scalar field
* Non-Cartesian scale-up coordinates
* Fixed mesh refinement
* OpenMP parallelization 
* For example, what can be done by this code with the default setting is explained [here](Description) in detail.
* Please check [COSMOS-S](https://github.com/cmyoo/cosmos-s), derived from COSMOS with the CARTOON method (all items listed above are inherited), if you are only interested in spherical cases. 
<!-- ### COSMOS-S for 1+1 spherical simulations -->
<!-- * https://github.com/cmyoo/cosmos-s  -->
<!-- * Derived from COSMOS with the CARTOON method (all items listed above are inherited) -->


<!-- Please visit [https://sites.google.com/view/cosmoscode/](https://sites.google.com/view/cosmoscode/) for a list of publications using COSMOS. -->

### How do we make our new project?
- There are only three steps to start the simplest project written in [Getting Started](Getting-Started).
- After checking out the simplest case, please see some actual [Examples](Examples).


### Where can we find the detail of source code?
- Here we provide [API documentation](COSMOS-API-DOCUMENTATION).
- Furthermore, we explain the methods used in COSMOS by [Method Details](Method-Details).

### How can we get support or contribute to COSMOS project?
- [Support, contributions, contact](Support,-contributions,-contact)


<!-- ### Samples for test runs in COSMOS (3+1-dimensional simulation) -->

<!-- * [Evolution of a single-mode perturbation](Evolution-of-a-single-mode-perturbation) -->
<!-- * [Adiabatic spherically symmetric initial fluctuation](Adiabatic-spherically-symmetric-initial-fluctuation) -->
<!-- * [Spherically symmetric iso-curvature](https://github.com/cmyoo/cosmos/wiki/Spherically-symmetric-isocurvature) -->

### References

<a id="ref-1"></a>[1]:
C. Yoo, and H. Okawa, and K. Nakao, Phys. Rev. Lett. 111, 161102 (2013), Black Hole Universe: Time Evolution

<a id="ref-2"></a>[2]:
H. Okawa, and H. Witek, and V. Cardoso, Phys. Rev. D 89, 104032 (2014), Black holes and fundamental fields in Numerical Relativity: initial data construction and evolution of bound states

<a id="ref-3"></a>[3]:
M. Shibata and T. Nakamura, Phys. Rev. D 52, 5428 (1995), Evolution of three-dimensional
gravitational waves: Harmonic slicing case.

<a id="ref-4"></a>[4]:
T. W. Baumgarte and S. L. Shapiro, Phys. Rev. D 59, 024007 (1998), arXiv:gr-qc/9810065,
On the numerical integration of Einstein’s field equations.

<a id="ref-5"></a>[5]:
T. Yamamoto, M. Shibata, K. Taniguchi, Phys.Rev.D 78 (2008), 064054, Simulating coalescing compact binaries by a new code SACRA

