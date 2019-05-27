# meca3 Wiki

Welcome to the meca3 wiki. Here is contained the full documentation of the module.

#### Motivations

I have written this package because I founded myself repeating a lot of code related
to mechanics and 3D space manipulation, especially when doing 3D games and animations.

I started to write linear algebra framework but it was very inefficient since Javascript
is very slow for maths.

I decided to write an optimized package only for geometry and mechanics in 3D space so I can 
later **save time** and have a **robust basis** for projects that needs mechanics

#### Basic concepts

meca3 library is designed to :
- Represent a _vector_ and a _point_ in 3D space
- Represent the _trajectory_ of a point in 3D space
- Represent a _3x3 matrix_
- Perform _geometrical transformations_
- Solve ODE representing a point moving into a time dependant _field_

The module is divided in sub-modules. Each of theses contains a class with the same name of the sub-module. For example,
`Vector3.js` sub-module contains the `Vector3` class.