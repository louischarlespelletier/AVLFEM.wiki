The method AVLFEM uses to assemble the linear system of equation requires 4 tables. The definition and construction guide line for every table is described bellow.

# Background theory

Solving in FEM means finding a solution to a linear system of equation which looks like the following

![LIN FEM SYS](http://mathurl.com/zq7vj6g.png)

Where superscript _I_ is unknown (from french _Inconnus_) and superscript _C_ is known (from french _Connus_)

# COOR

The COOR table (for COORdinates) stores indexed values of every geometrical and evaluation points where the discrete solution _u<sub>i</sub>_ of _U<sup>I</sup>_ will be solved. On paper the table would look like the one bellow. This table is created during the meshing operation.

| id  |X<sub>coor</sub>|Y<sub>coor</sub>|
|:---:|----------------|----------------|
|  1  | x<sub>1</sub>  | y<sub>1</sub>  |
|  2  | x<sub>2</sub>  | y<sub>2</sub>  |
|  \: |      \:        |      \:        |
|   . |       .        |       .        |
|  n  | x<sub>n</sub>  | y<sub>n</sub>  |

# NUMER

The NUMERotation table is used to give an id number to every discrete _u<sub>i</sub>_. This table allows to separate the points in the known vector (_U<sup>C</sup>_) and the unknown vector (_U<sup>I</sup>_). The id numbers (the _u<sub>n</sub>_ column bellow) refers to the id column of COOR. First the unknown points (_U<sup>I</sup>_) are assigned then the known points (_U<sup>C</sup>_) are assigned.

># TO DO
* NUMER table
* CONNEC definition
* CONNEC table
* ADRES definition
* ADRES creation procedure


