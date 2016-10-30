# Heat Distribution Exo

The best way to explain how a PDE is solved using FEM is by doing a practical application. The classical steady state heat distribution over a square plate has been chosen for the following example. 

# The Problem

A simple representation of heat transfer would be that of a heat sink blade as shown bellow.

![HeatSinkProblem](https://github.com/louischarlespelletier/AVLFEM/wiki/Attachments/008-Heat-Sink/ProblemDefinition.png)

We want to know the temperature (heat) distribution on the sink if a constant temperature of T<sub>0</sub> is applied at one side and free air surrounds every other side.

# The Heat Equation

!!! Warning !!! There is a LOT of math involved in FEM so it's harder to understand without any. If you don't want any math you can skip to [the next section](https://github.com/louischarlespelletier/AVLFEM/wiki/008-Heat-Distribution#the-mesh).

Using the steady state heat distribution as follows.

![HeatEquation](http://mathurl.com/h9tdgw7.png)

!!! Warning !!! again math is going to get heavy from here.

## The variational formulation

We are going to start by reducing the order of the PDE by using Hilbert space V which we assume containt a function v so as to verify the following statement.

let ![](http://mathurl.com/zmsxccv.png) and ![](http://mathurl.com/jk8zjsb.png)

The order reduction will be applied by multiplying v to the heat equation and integrating over the domain as per the following result.



# The mesh

![HeatSinkProblem](https://github.com/louischarlespelletier/AVLFEM/wiki/Attachments/008-Heat-Sink/MeshExo.png)



[TO DO]
* Domain fig
* Transcription
* Revision