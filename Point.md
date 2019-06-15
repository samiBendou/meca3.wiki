<a name="Point"></a>

## Point
**Kind**: global class  
**Brief**: material point  
**Details**: `Point` class represents physics _material points_ model in a _frame_.

Construct a material point by giving a mass and optionally a trajectory

#### Features

- **Manipulate the trajectory** of the point

- **Manipulate speed and position** of the point

- **Change frame** of the point

- Move point by giving a solver to **generate the trajectory**  
**Author**: samiBendou  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| trajectory | <code>BufferTrajectory</code> | trajectory of the point |
| mass | <code>number</code> | mass of the point |
| position | <code>Vector3</code> | relative current position |
| speed | <code>Vector3</code> | relative current speed |
| solver | <code>Solver</code> | solver used to generate the trajectory |
| du | <code>Vector3</code> | current position step (differential) |
| dt | <code>number</code> | current time step (differential) |
| x | <code>number</code> | cartesian position |
| y | <code>number</code> | cartesian position |
| z | <code>number</code> | cartesian position |
| r | <code>number</code> | spherical position |
| rxy | <code>number</code> | cylindrical position |
| theta | <code>number</code> | cylindrical and spherical position |
| phi | <code>number</code> | spherical position |
| lat | <code>number</code> | latitude position |
| lon | <code>number</code> | longitude position |
| vx | <code>number</code> | cartesian speed |
| vy | <code>number</code> | cartesian speed |
| vz | <code>number</code> | cartesian speed |
| vr | <code>number</code> | spherical speed |
| vrxy | <code>number</code> | cylindrical speed, equals to **drxy/dt** |
| vtheta | <code>number</code> | cylindrical and spherical speed, equals to **dtheta/dt** |
| vphi | <code>number</code> | spherical speed, equals to **dphi/dt** |


* [Point](#Point)
    * _instance_
        * [.init([u0], [v0], [dt0], [field])](#Point+init) ⇒ [<code>Point</code>](#Point)
        * [.update([dt], [origin], [method])](#Point+update) ⇒ [<code>Point</code>](#Point)
        * [.reframe(p)](#Point+reframe) ⇒ [<code>Point</code>](#Point)
    * _static_
        * [.zeros([mass], [frame], [size])](#Point.zeros) ⇒ [<code>Point</code>](#Point)

<a name="Point+init"></a>

### point.init([u0], [v0], [dt0], [field]) ⇒ [<code>Point</code>](#Point)
**Kind**: instance method of [<code>Point</code>](#Point)  
**Returns**: [<code>Point</code>](#Point) - reference to this  
**Brief**: initialize the point with position and speed  

| Param | Type | Description |
| --- | --- | --- |
| [u0] | <code>Vector3</code> | initial position |
| [v0] | <code>Vector3</code> | initial speed |
| [dt0] | <code>number</code> | initial time step |
| [field] | <code>function</code> | field used with the solver |

<a name="Point+update"></a>

### point.update([dt], [origin], [method]) ⇒ [<code>Point</code>](#Point)
**Kind**: instance method of [<code>Point</code>](#Point)  
**Returns**: [<code>Point</code>](#Point) - reference to this  
**Brief**: updates the position of the point  
**Details**: Solves a step of the ODE of the solver and update position.  

| Param | Type | Description |
| --- | --- | --- |
| [dt] | <code>number</code> | time step for this iteration |
| [origin] | <code>Vector3</code> | origin to set for the solution |
| [method] | <code>Solver.methods</code> | method to use for this step |

<a name="Point+reframe"></a>

### point.reframe(p) ⇒ [<code>Point</code>](#Point)
**Kind**: instance method of [<code>Point</code>](#Point)  
**Returns**: [<code>Point</code>](#Point) - reference to this  
**Brief**: changes the frame of the point  
**Details**: The whole trajectory of the point is changed.  

| Param | Type | Description |
| --- | --- | --- |
| p | [<code>Point</code>](#Point) | point to set as frame |

<a name="Point.zeros"></a>

### Point.zeros([mass], [frame], [size]) ⇒ [<code>Point</code>](#Point)
**Kind**: static method of [<code>Point</code>](#Point)  
**Returns**: [<code>Point</code>](#Point) - new instance of point  
**Brief**: point located at zero  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [mass] | <code>number</code> |  | mass of the point |
| [frame] | <code>Vector3</code> |  | absolute coordinates of the frame of the point |
| [size] | <code>number</code> | <code>2</code> | size of the trajectory buffer |

