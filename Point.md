<a name="Point"></a>

## Point
**Kind**: global class  
**Brief**: material point  
**Details**: `Point` class represents physics _material points_ model in a _frame_.

Construct a material point by giving a mass and optionally a trajectory

#### Features

- Manipulate the trajectory of the point

- Get speed and position of the point

- Change frame of the point

- Move point by giving a solver for the trajectory

- Manipulate current relative position and speed in current frame  
**Author**: samiBendou  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| x | <code>Number</code> | cartesian position |
| y | <code>Number</code> | cartesian position |
| z | <code>Number</code> | cartesian position |
| r | <code>Number</code> | spherical position |
| rxy | <code>Number</code> | cylindrical position |
| theta | <code>Number</code> | cylindrical and spherical position |
| phi | <code>Number</code> | spherical position |
| lat | <code>Number</code> | latitude position |
| lon | <code>Number</code> | longitude position |
| vx | <code>Number</code> | cartesian speed |
| vy | <code>Number</code> | cartesian speed |
| vz | <code>Number</code> | cartesian speed |
| vr | <code>Number</code> | spherical speed |
| vrxy | <code>Number</code> | cylindrical speed |
| vtheta | <code>Number</code> | cylindrical and spherical speed |
| vphi | <code>Number</code> | spherical speed |


* [Point](#Point)
    * [.update(solver)](#Point+update) ⇒ [<code>Point</code>](#Point)
    * [.reframe(point)](#Point+reframe) ⇒ [<code>Point</code>](#Point)

<a name="Point+update"></a>

### point.update(solver) ⇒ [<code>Point</code>](#Point)
**Kind**: instance method of [<code>Point</code>](#Point)  
**Returns**: [<code>Point</code>](#Point) - reference to this  
**Brief**: updates the position of the point  
**Details**: Solves a step of the ODE of the solver and update position.  

| Param | Type | Description |
| --- | --- | --- |
| solver | <code>Solver</code> | solver to use to calculate next position |

<a name="Point+reframe"></a>

### point.reframe(point) ⇒ [<code>Point</code>](#Point)
**Kind**: instance method of [<code>Point</code>](#Point)  
**Returns**: [<code>Point</code>](#Point) - reference to this  
**Brief**: changes the frame of the point  
**Details**: The whole trajectory of the point is changed.  

| Param | Type | Description |
| --- | --- | --- |
| point | [<code>Point</code>](#Point) | point to set as frame |

