# Build Tables

> Inspired by course notes<sup>[ [1] ](https://github.com/louischarlespelletier/AVLFEM/wiki/010-Meshing-Tables#references)</sup>

### Edges

![EDGEfig](./Attachments/010-Mesh-Tables/EdgeFig.png)

|S<sub>1</sub>|S<sub>2</sub>|E<sub>L</sub>|S<sub>L</sub>|E<sub>R</sub>|S<sub>R</sub>|
|:-----------:|:-----------:|:-----------:|:-----------:|:-----------:|:-----------:|
|      .      |      .      |      .      |      .      |      .      |      .      |
|      :      |      :      |      :      |      :      |      :      |      :      |
|      :      |      :      |      :      |      :      |      :      |      :      |

### Front

![FRONTfig](./Attachments/010-Mesh-Tables/FrontFig.png)

|Ed<sub>0</sub>|S<sub>1</sub>|S<sub>2</sub>|Ed<sub>-1</sub>|S<sub>-1</sub>|Ed<sub>+1</sub>|S<sub>+1</sub>|
|:-----------:|:-----------:|:-------------:|:------------:|:-------------:|:------------:|:------------:|
|      .      |      .      |       .       |       .      |       .       |      .       |      .       |
|      :      |      :      |       :       |       :      |       :       |      :       |      :       |
|      :      |      :      |       :       |       :      |       :       |      :       |      :       |


# Output Tables

## COOR

| X | Y | Z |
|:-:|:-:|:-:|
| . | . | . |
| : | : | : |
| : | : | : |

## ELEM family

> S<sub>gi</sub> denotes a geometric node.

> S<sub>ci</sub> denotes a calculation node (non geometric).

### Triangular Elements

#### Linear<sup>[ [2] ](https://github.com/louischarlespelletier/AVLFEM/wiki/010-Meshing-Tables#references)</sup>

![TriLinfig](./Attachments/010-Mesh-Tables/LinTRI.png)

|S<sub>g1</sub>|S<sub>g2</sub>|S<sub>g3</sub>|
|:------------:|:------------:|:------------:|
|       .      |       .      |       .      |
|       :      |       :      |       :      |
|       :      |       :      |       :      |


#### Quadratic<sup>[ [2] ](https://github.com/louischarlespelletier/AVLFEM/wiki/010-Meshing-Tables#references)</sup>

![TriQuadfig](./Attachments/010-Mesh-Tables/QuadTRI.png)

|S<sub>g1</sub>|S<sub>g2</sub>|S<sub>g3</sub>|S<sub>c1</sub>|S<sub>c2</sub>|S<sub>c3</sub>|
|:------------:|:------------:|:------------:|:------------:|:------------:|:------------:|
|       .      |       .      |       .      |       .      |       .      |       .      |
|       :      |       :      |       :      |       :      |       :      |       :      |
|       :      |       :      |       :      |       :      |       :      |       :      |

### Trapezoidal element

#### Linear<sup>[ [2] ](https://github.com/louischarlespelletier/AVLFEM/wiki/010-Meshing-Tables#references)</sup>

|S<sub>g1</sub>|S<sub>g2</sub>|S<sub>g3</sub>|S<sub>g4</sub>|
|:------------:|:------------:|:------------:|:------------:|
|       .      |       .      |       .      |       .      |
|       :      |       :      |       :      |       :      |
|       :      |       :      |       :      |       :      |

#### Quadratic<sup>[ [2] ](https://github.com/louischarlespelletier/AVLFEM/wiki/010-Meshing-Tables#references)</sup>

|S<sub>g1</sub>|S<sub>g2</sub>|S<sub>g3</sub>|S<sub>g4</sub>|S<sub>c1</sub>|S<sub>c2</sub>|S<sub>c3</sub>|S<sub>c4</sub>|S<sub>c5</sub>|
|:------------:|:------------:|:------------:|:------------:|:------------:|:------------:|:------------:|:------------:|:------------:|
|       .      |       .      |       .      |       .      |       .      |       .      |       .      |       .      |       .      |
|       :      |       :      |       :      |       :      |       :      |       :      |       :      |       :      |       :      |
|       :      |       :      |       :      |       :      |       :      |       :      |       :      |       :      |       :      |

[TO DO]
* Create a fig for each element.
* Add tables for specialized element accordingly.
* Add figs for specialized elements.

> # References

> [1] Camarero, R.MEC6212: Génération de maillage, Course notes. 

> [2] Fortin, A. et Garon, A. "Les élément finis: de la théorie à la pratique".