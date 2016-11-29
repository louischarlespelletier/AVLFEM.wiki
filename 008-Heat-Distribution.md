The best way to explain how a PDE is solved using FEM is by doing a practical application. The classical steady state heat distribution over a square plate has been chosen for the following example. 

# The Problem

A simple representation of heat transfer would be that of a thick heat sink blade as shown bellow.

> ![HeatSinkProblem](https://github.com/louischarlespelletier/AVLFEM/wiki/Attachments/008-Heat-Sink/ProblemDefinition.png)
>> Heat sink cross section

We want to know the temperature (heat) distribution on the sink if a constant temperature of T<sub>0</sub> is applied at one side and free air surrounds every other side.

## The Heat Equation

> !!! Warning !!! There is a LOT of math involved in FEM therefore it's quite impossible to explain without any. If you wish the you can skip to [the next section](https://github.com/louischarlespelletier/AVLFEM/wiki/008-Heat-Distribution#the-mesh).

As said earlier we want to know the temperature distibution on the cross section surface. The heat distribution equation gives us that as follows.

> ![HeatEquation](http://mathurl.com/guozsg3.png)
[//] : # -\vec{\nabla}\cdot{}(k\vec{\nabla}T)=0
>> Where T is the temperature and k is the thermal conductivity of the heat sink.
>>The equation above normally takes into account time dependent variation and other coefficient. For the purpose of clarity these terms have been neglected. For more information we encourage you to [read further](https://en.wikipedia.org/wiki/Heat_equation).



## The variational formulation

We are going to start by reducing the order of the PDE by using Hilbert space V which we assume contains a function v so as to verify the following statement.

> let ![](http://mathurl.com/zmsxccv.png) and ![](http://mathurl.com/jk8zjsb.png)

The order reduction will be applied by multiplying v to the heat equation and integrating over the domain as per the following result.

> ![](http://mathurl.com/zwk9dt2.png)
>> This formulation is known as "Variational Formulation" or "Weak Formulation"

## Building the linear problem

The way FEM solves a PDE is by assembling a linear system of equation out of the weak formulation. The form we are aiming for is the following.

> ![](http://mathurl.com/jozppue.png)

This system will give discrete values of T on the heat sink surface.

### Discrete formulation

To build this system we need a numerical approximation of T which is defined by the Ritz method as follows

> ![](http://mathurl.com/jd9ybv7.png)
>> Where n is the length of {T} and ![](http://mathurl.com/jlxzs5w.png) is a test function of V.

By applying the Ritz method to the variational formulation we obtain the following result.

> ![](http://mathurl.com/z6vtk9a.png)

### Element wise formulation

You can use a wide variety of elements to divide the surface but the simplest formulation for this problem would be to use a linear element with a triangular surface. Basically it means we imply a linear expression of ![](http://mathurl.com/zrd6kdq.png). Therefore on a single element noted "K" we will use the elemental variational expression as follows.

> ![ElemVarEq](http://mathurl.com/zf3qe2d.png)
>> Where S<sub>K</sub> is a secondary value as opposed to {F} the primary value of this problem. Noting that for our system F=0.



[TO DO]
* Element Fig

# The mesh

![HeatSinkProblem](https://github.com/louischarlespelletier/AVLFEM/wiki/Attachments/008-Heat-Sink/MeshExo.png)

## COOR table
The first table genrated from the mesh is the COOR table which contains every XY coordinate that will be used to define an element. The [tables handbook](https://github.com/louischarlespelletier/AVLFEM/wiki/010-Meshing-Tables#coor) has more information on the subject.

The above mesh uses linear elements so COOR will only contain geometrical nodes. If we would have used a quadratic element the table would have listed the non-geometrical nodes or calculation nodes.

| Node id | X   | Y   |
|:-------:|:---:|:---:|
| 1       | 0.0 | 0.0 |
| 2       | 0.5 | 0.0 |
| 3       | 1.0 | 0.0 |
| 4       | 1.0 | 0.5 |
| 5       | 1.0 | 1.0 |
| 6       | 0.5 | 1.0 |
| 7       | 0.0 | 1.0 |
| 8       | 0.0 | 0.5 |
| 9       | 0.5 | 0.5 |
> Here the Node id column has been added for clarity and is not a part of the standard table.

## ELEM Table

As mentionned earlier the problem uses linear [triangular element](https://github.com/louischarlespelletier/AVLFEM/wiki/010-Meshing-Tables#linear-2-).

| ELEM id | e1 | e2 | e3 |
|:-------:|:--:|:--:|:--:|
| 1       | 1  | 2  | 8  |
| 2       | 2  | 3  | 4  |
| 3       | 4  | 5  | 6  |
| 4       | 8  | 6  | 7  |
| 5       | 8  | 9  | 6  |
| 6       | 2  | 9  | 8  |
| 7       | 2  | 4  | 9  |
| 8       | 9  | 4  | 6  |

## NUMER

The problem definition already contains known values of T along the edge. Therefore we need to remove them from the linear system of equation. Altought there are a number of ways to do so we find it easier to sort known nodes from unknown nodes. The NUMER table is used for this purpose.

First only the numbered nodes are assigned a new Node Id.

| COOR id | NUMER id |
|:-------:|:--------:|
| 1       | -        |
| 2       | -        |
| 3       | -        |
| 4       | 1        |
| 5       | 2        |
| 6       | 3        |
| 7       | 4        |
| 8       | 5        |
| 9       | 6        |

After the known nodes are numbered.

| COOR id | NUMER id |
|:-------:|:--------:|
| 1       | 7        |
| 2       | 8        |
| 3       | 9        |
| 4       | 1        |
| 5       | 2        |
| 6       | 3        |
| 7       | 4        |
| 8       | 5        |
| 9       | 6        |

## ADRES
The ADRES table is an  updated ELEM table where the NUMER id are used instead of the COOR id.


| ADRES id | a1 | a2 | a3 |
|:--------:|:--:|:--:|:--:|
| 1        | 7  | 8  | 5  |
| 2        | 8  | 9  | 1  |
| 3        | 1  | 2  | 3  |
| 4        | 5  | 3  | 4  |
| 5        | 5  | 6  | 3  |
| 6        | 8  | 6  | 5  |
| 7        | 8  | 1  | 6  |
| 8        | 6  | 1  | 3  |

> [TO DO]
> * Assembling the linear system
> * Solving for {T} and {S}

