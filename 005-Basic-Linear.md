# Basic linear equation O<sup>2</sup>

The following equation is a general equation that can be modified to represent multiple physical phenomena. The [exemples](https://github.com/louischarlespelletier/AVLFEM/wiki/003-Exemples) section covers how to use this template in AVLFEM.

## Partial differential expression<sup>[ [1] ](https://github.com/louischarlespelletier/AVLFEM/wiki/005-Basic-Linear#references)</sup>

![PDE lin O(h2)](http://mathurl.com/jjrmluh.png)

where the solution is given for variable _u_.

Vector function _a:=[a<sub>1</sub>(x,y) a<sub>2</sub>(x,y)]<sup>T</sup>_ and normal functions _b(x,y)_, _c(x,y)_ and _f(x,y)_ are user defined and control what physical problem is being solved.

Normal functions _g(x,y)_ and _h(x,y)_ are Dirichlet (exact solution) and Neumann (first order derivative solution) boundary condition respectively.

## Weak formulation

![PDE lin O2 weak](http://mathurl.com/jjghnys.png)

> # References
> [1] 
S. Dufour, "Projet Automne 2015", Cours MTH8207 Mathématique des éléments finis. [Online](http://mth8207.mathappl.polymtl.ca/coordonnees.html)
