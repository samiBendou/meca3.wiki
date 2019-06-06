<a name="Trajectory"></a>

## Trajectory
**Kind**: global class  
**Brief**: trajectory of a mobile  
**Details**: `Field` class represent a _system_ of material points attracted in a _field_.

Construct a field by giving an array of points.

#### Features

- Move all the points with dependant dynamic by giving a solver

- Represent all the points in the same frame  
**Author**: samiBendou  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| points | <code>Array</code> | non empty array of `Point` objects composing the system |
| solver | <code>Solver</code> | solver used to represent the field |
| frame | <code>Point</code> | point used as frame of other points |
| bcenter | <code>Point</code> | barycenter of the points |

