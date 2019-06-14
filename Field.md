<a name="Field"></a>

## Field
**Kind**: global class  
**Brief**: trajectory of a mobile  
**Details**: `Field` class represent a _system_ of material points attracted in a _field_.

Set `withMass` to `true property to simulate 2nd Newton law dynamic.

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
| withMass | <code>boolean</code> | `true` if the solver field value is divided by the mass of the point |


* [Field](#Field)
    * [.update([dt], [origin], [method])](#Field+update) ⇒ [<code>Field</code>](#Field)
    * [.reframe(p)](#Field+reframe) ⇒ [<code>Field</code>](#Field)

<a name="Field+update"></a>

### field.update([dt], [origin], [method]) ⇒ [<code>Field</code>](#Field)
**Kind**: instance method of [<code>Field</code>](#Field)  
**Returns**: [<code>Field</code>](#Field) - reference to this  
**Brief**: updates the position of all the points  
**Details**: Solves a step of the ODE of the solver and update position.  

| Param | Type | Description |
| --- | --- | --- |
| [dt] | <code>number</code> | time step for this iteration |
| [origin] | <code>Vector3</code> | origin to set for the solution |
| [method] | <code>Solver.methods</code> | method to use for this step |

<a name="Field+reframe"></a>

### field.reframe(p) ⇒ [<code>Field</code>](#Field)
**Kind**: instance method of [<code>Field</code>](#Field)  
**Returns**: [<code>Field</code>](#Field) - reference to this  
**Brief**: changes the frame of all the points  
**Details**: The whole trajectory of each point is changed.  

| Param | Type | Description |
| --- | --- | --- |
| p | <code>Point</code> | point to set as frame of each point |

