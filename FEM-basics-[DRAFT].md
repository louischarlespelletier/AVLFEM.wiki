This wiki page will go over the basic concepts needed to understand FEM in general.

# What you need

Any FEM solver needs at least 3 elements to work regardless of what solver your using.

1. A partial differential equation (PDE) (Physics equation like heat transfer)
2. A closed domain in space. (AVL support only 2D space for now)
3. A form of solution for every boundary. (More on that bellow)

# Solving a problem using FEM

The steps to solve a PDE are usually the same and will follow the structure bellow.

1. A mesher divides the domain into smaller elements.
2. The solution given for the boundary is applied.
3. The solver assembles a linear system for every element.
4. The linear system is solved giving a solution to the PDE.
5. The solution is printed and stored.

[TO DO]
* Review first draft