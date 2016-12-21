The best way to explain how a PDE is solved using FEM is by doing a practical application. The classical steady state heat distribution over a square plate has been chosen for the following example. 

# The Problem

A simple representation of heat transfer would be that of a thick heat sink blade that is heat from the bottom. A cross section of this situation is shown bellow.

> ![HeatSinkProblem](https://github.com/louischarlespelletier/AVLFEM/wiki/Attachments/008-Heat-Sink/ProblemDefinition.png)
>> Heat sink cross section

We want to know the temperature (heat) distribution on the gray surface of the cross section when a uniform temperature of T<sub>0</sub> is applied on the bottom and air surrounds the rest of the heat sink.

## The Heat Equation

> !!! Warning !!! There is a LOT of math involved in FEM therefore it's quite impossible to explain without any. If you wish the you can skip to [the next section](https://github.com/louischarlespelletier/AVLFEM/wiki/008-Heat-Distribution#the-mesh).

As said earlier we want to know the temperature distibution on the cross section surface. The heat distribution equation gives us that as follows.

> ![HeatEquation](http://mathurl.com/guozsg3.png)
>> Where T is the temperature and k is the thermal conductivity of the heat sink.

>>The equation above normally takes into account time dependent variation and other coefficient. For the purpose of clarity these terms have been neglected. For more information we encourage you to [read further](https://en.wikipedia.org/wiki/Heat_equation).

Based on the problem stated above we can state the following.

> ![Boudary condition](http://mathurl.com/z8vzj9x.png)
>> These are whats know has *Boundary Condition*. There mathematical expression of what's happening around the heat sink cross section. 

>> In leman terms t_<sub>0</sub> is the temperature at the bottom of the heat sink and q is basicly the heat flow from the sides to the air.

## Why FEM at this point?

Normaly PDE recquire FEM when the analytical solution is non-existant (full Navier-Stokes for exemple) or very difficult to find (time dependent heat distribution).

In those case it's preferable to evaluate the numerical value on selected coordinates of the domain rather then having the complete mathematical solution. This is what FEM allows us to do.

# Discretizing the domain.

The first step is to review our domain and choose where we want to evaluate the temperature on the grey surface. These nodes will be used to build the mesh wich can be seen bellow.

> ![HeatSinkProblem](https://github.com/louischarlespelletier/AVLFEM/wiki/Attachments/008-Heat-Sink/MeshExo.png)
>> The discrete domain

>> values in brackets [] are nodes and values in parentese () are elements.
>> Nodes [1], [2] and [3] represent the bottom of the heat sink.

There is an array of tables that are needed for the rest of the method. 

## The COOR table

This table stores all nodes.

>| Node id | X   | Y   |
>|:-------:|:---:|:---:|
>| 1       | 0.0 | 0.0 |
>| 2       | 0.5 | 0.0 |
>| 3       | 1.0 | 0.0 |
>| 4       | 1.0 | 0.5 |
>| 5       | 1.0 | 1.0 |
>| 6       | 0.5 | 1.0 |
>| 7       | 0.0 | 1.0 |
>| 8       | 0.0 | 0.5 |
>| 9       | 0.5 | 0.5 |
>> Here the Node id column has been added for clarity and is not a part of the standard table.

## The ELEM table

This table stores every elements. The definition of an element is made by refering every geometrical composing that element.


>| ELEM id | S1 | S2 | S3 |
>|:-------:|:--:|:--:|:--:|
>| 1       | 1  | 2  | 8  |
>| 2       | 2  | 3  | 4  |
>| 3       | 4  | 5  | 6  |
>| 4       | 8  | 6  | 7  |
>| 5       | 8  | 9  | 6  |
>| 6       | 2  | 9  | 8  |
>| 7       | 2  | 4  | 9  |
>| 8       | 9  | 4  | 6  |
>> The table only needs 3 columns because we are using triangular element.

>> A *second* set of column would have been used to refer to the calculation node (e<sub>c</sub>).

## The NUMER table

This table is a bit uncommon but the AVLFEM team feels it's a usefull table.

We will see later that solving basicly represents solving a linear system of equation. The NUMER table helps in saving time when solving the linear system.

First only the numbered nodes are assigned a new Node Id.

>| COOR id | NUMER id |
>|:-------:|:--------:|
>| 1       | -        |
>| 2       | -        |
>| 3       | -        |
>| 4       | 1        |
>| 5       | 2        |
>| 6       | 3        |
>| 7       | 4        |
>| 8       | 5        |
>| 9       | 6        |

After the known nodes are numbered.

>| COOR id | NUMER id |
>|:-------:|:--------:|
>| 1       | 7        |
>| 2       | 8        |
>| 3       | 9        |
>| 4       | 1        |
>| 5       | 2        |
>| 6       | 3        |
>| 7       | 4        |
>| 8       | 5        |
>| 9       | 6        |

## The ADRES table

The ADRES table is an  updated ELEM table where the NUMER id are used instead of the COOR id.


>| ADRES id | a1 | a2 | a3 |
>|:--------:|:--:|:--:|:--:|
>| 1        | 7  | 8  | 5  |
>| 2        | 8  | 9  | 1  |
>| 3        | 1  | 2  | 3  |
>| 4        | 5  | 3  | 4  |
>| 5        | 5  | 6  | 3  |
>| 6        | 8  | 6  | 5  |
>| 7        | 8  | 1  | 6  |
>| 8        | 6  | 1  | 3  |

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