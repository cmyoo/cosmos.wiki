### Apparent horizon finder

We follow the procedure given in Ref. [\[1\]](#ref-1) employing the numerical integration method of IMLUCGS (incomplete modified lower-upper decomposition and conjugate gradient squared). 
Careful setting of the boundary condition is needed. The default setting is adapted to the calculation domain described in [Description](Description) for a horizon in the center. 

### Excision

Excision of the black hole interior can be performed by setting appropriate parameters. 
We follow the procedure proposed in Ref. [\[2\]](#ref-2). 
In the default setting, the grid number for the excised region ("exg", excision grid) is set 5 in `par_ini.d`. 
The excision is turned on in the main loop written in `cosmos.cpp` through the function "set_excflags_square()" when the horizon is found. 
If excision is not needed, this part should be commented out. 

---------References

<a id="ref-1"></a>[1]:
M. Shibata, Phys.Rev.D 55 (1997) 2002-2013, Apparent horizon finder for a special family of space-times in 3-D numerical relativity. 

<a id="ref-2"></a>[2]:
M. Alcubierre and B. Bruegmann, Phys. Rev. D63, 104006 (2001), arXiv:gr-qc/0008067,
Simple excision of a black hole in (3+1)-numerical relativity.