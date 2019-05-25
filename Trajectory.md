## Classes

<dl>
<dt><a href="#Trajectory">Trajectory</a></dt>
<dd></dd>
<dt><a href="#Trajectory">Trajectory</a></dt>
<dd></dd>
</dl>

<a name="Trajectory"></a>

## Trajectory
**Kind**: global class  
**Date**: 09/05/2019  
**Brief**: Represents the trajectory of a point pair  
**Details**: The trajectory is stored into memory as an array of PointPair representing the successive positions
of a mobile over time. The value of the array must be chronological ordered.

Each value of the array denotes the position of both the mobile and the observer at a given time.

Trajectory class is designed to perform continuous representation of a trajectory from a discrete set of
positions

Trajectory class allows to compute the duration and time along the trajectory

You have to provide a time step for the trajectory in order to compute speed and acceleration.
The time step e be variable but if so you have to precise the value of each time step in an array.  
**Author**: samiBendou sbdh75@gmail.com  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| first | <code>PointPair</code> | initial position in trajectory |
| last | <code>PointPair</code> | last position in trajectory |
| nexto | <code>PointPair</code> | position next to last in trajectory |
| length | <code>number</code> | total length of the trajectory |
| origins | <code>Array</code> | array containing all the origins of the positions in trajectory |
| absolute | <code>Array</code> | array containing all the absolute position of the positions in trajectory |


* [Trajectory](#Trajectory)
    * _instance_
        * [.at(s)](#Trajectory+at) ⇒ <code>PointPair</code>
        * [.t(s)](#Trajectory+t) ⇒ <code>number</code>
        * [.duration(i)](#Trajectory+duration) ⇒ <code>number</code>
        * [.get(i)](#Trajectory+get) ⇒ <code>PointPair</code>
        * [.add(pair, step)](#Trajectory+add) ⇒ [<code>Trajectory</code>](#Trajectory)
        * [.clear()](#Trajectory+clear) ⇒ [<code>Trajectory</code>](#Trajectory)
    * _static_
        * [.cstStep(pairs, step)](#Trajectory.cstStep) ⇒ [<code>Trajectory</code>](#Trajectory)
        * [.cstOrigin(vectors, origin, step)](#Trajectory.cstOrigin) ⇒ [<code>Trajectory</code>](#Trajectory)

<a name="Trajectory+at"></a>

### trajectory.at(s) ⇒ <code>PointPair</code>
**Kind**: instance method of [<code>Trajectory</code>](#Trajectory)  
**Returns**: <code>PointPair</code> - value of position at parameter s  
**Brief**: Get position at real index  
**Details**: The trajectory is made continuous by using linear interpolation between the point pairs in trajectory.
The real index is the curvilinear abscissa.  

| Param | Type | Description |
| --- | --- | --- |
| s | <code>number</code> | curvilinear abscissa, real between 0 and the number of point pairs in trajectory |

<a name="Trajectory+t"></a>

### trajectory.t(s) ⇒ <code>number</code>
**Kind**: instance method of [<code>Trajectory</code>](#Trajectory)  
**Returns**: <code>number</code> - value of duration at parameter s  
**Brief**: Get duration at real index  
**Details**: The time is made continuous by using linear interpolation between the steps in trajectory.
The real index is the curvilinear abscissa.  

| Param | Type | Description |
| --- | --- | --- |
| s | <code>number</code> | curvilinear abscissa, real between 0 and the number of point pairs in trajectory |

<a name="Trajectory+duration"></a>

### trajectory.duration(i) ⇒ <code>number</code>
**Kind**: instance method of [<code>Trajectory</code>](#Trajectory)  
**Returns**: <code>number</code> - value of duration at index i  
**Brief**: Get duration at integer index  
**Details**: The duration is the partial sum of the steps  

| Param | Type | Description |
| --- | --- | --- |
| i | <code>number</code> | index of point pair |

<a name="Trajectory+get"></a>

### trajectory.get(i) ⇒ <code>PointPair</code>
**Kind**: instance method of [<code>Trajectory</code>](#Trajectory)  
**Returns**: <code>PointPair</code> - position at index i  
**Brief**: Get position at integer index  

| Param | Type | Description |
| --- | --- | --- |
| i | <code>number</code> | index of point pair |

<a name="Trajectory+add"></a>

### trajectory.add(pair, step) ⇒ [<code>Trajectory</code>](#Trajectory)
**Kind**: instance method of [<code>Trajectory</code>](#Trajectory)  
**Returns**: [<code>Trajectory</code>](#Trajectory) - reference to this  
**Brief**: Add a new point pair to the trajectory  

| Param | Type | Description |
| --- | --- | --- |
| pair | <code>PointPair</code> | position point pair |
| step | <code>number</code> \| <code>undefined</code> | time step elapsed between last position |

<a name="Trajectory+clear"></a>

### trajectory.clear() ⇒ [<code>Trajectory</code>](#Trajectory)
**Kind**: instance method of [<code>Trajectory</code>](#Trajectory)  
**Returns**: [<code>Trajectory</code>](#Trajectory) - reference to this  
**Brief**: Clears the trajectory  
**Details**: Removes all pairs at steps  
<a name="Trajectory.cstStep"></a>

### Trajectory.cstStep(pairs, step) ⇒ [<code>Trajectory</code>](#Trajectory)
**Kind**: static method of [<code>Trajectory</code>](#Trajectory)  
**Returns**: [<code>Trajectory</code>](#Trajectory) - newly created trajectory  
**Brief**: Constant step trajectory  

| Param | Type | Description |
| --- | --- | --- |
| pairs | <code>Array</code> | array storing position of the object as a PointPair |
| step | <code>number</code> | time step between each position |

<a name="Trajectory.cstOrigin"></a>

### Trajectory.cstOrigin(vectors, origin, step) ⇒ [<code>Trajectory</code>](#Trajectory)
**Kind**: static method of [<code>Trajectory</code>](#Trajectory)  
**Returns**: [<code>Trajectory</code>](#Trajectory) - newly created trajectory  
**Brief**: Constant origin trajectory  
**Details**: The trajectory can also have a constant time step  

| Param | Type | Description |
| --- | --- | --- |
| vectors | <code>Array</code> | storing position of the object as a Vector3 |
| origin | <code>Vector3</code> | origin to use all along the trajectory |
| step | <code>Array</code> \| <code>number</code> | time step between each position |

<a name="Trajectory"></a>

## Trajectory
**Kind**: global class  
**Brief**: Construct a trajectory with given  
**Params**: <code>Array</code> pairs Array storing position of the object as a PointPair  
**Params**: <code>Array</code> steps Array storing the time step between each position  

* [Trajectory](#Trajectory)
    * _instance_
        * [.at(s)](#Trajectory+at) ⇒ <code>PointPair</code>
        * [.t(s)](#Trajectory+t) ⇒ <code>number</code>
        * [.duration(i)](#Trajectory+duration) ⇒ <code>number</code>
        * [.get(i)](#Trajectory+get) ⇒ <code>PointPair</code>
        * [.add(pair, step)](#Trajectory+add) ⇒ [<code>Trajectory</code>](#Trajectory)
        * [.clear()](#Trajectory+clear) ⇒ [<code>Trajectory</code>](#Trajectory)
    * _static_
        * [.cstStep(pairs, step)](#Trajectory.cstStep) ⇒ [<code>Trajectory</code>](#Trajectory)
        * [.cstOrigin(vectors, origin, step)](#Trajectory.cstOrigin) ⇒ [<code>Trajectory</code>](#Trajectory)

<a name="Trajectory+at"></a>

### trajectory.at(s) ⇒ <code>PointPair</code>
**Kind**: instance method of [<code>Trajectory</code>](#Trajectory)  
**Returns**: <code>PointPair</code> - value of position at parameter s  
**Brief**: Get position at real index  
**Details**: The trajectory is made continuous by using linear interpolation between the point pairs in trajectory.
The real index is the curvilinear abscissa.  

| Param | Type | Description |
| --- | --- | --- |
| s | <code>number</code> | curvilinear abscissa, real between 0 and the number of point pairs in trajectory |

<a name="Trajectory+t"></a>

### trajectory.t(s) ⇒ <code>number</code>
**Kind**: instance method of [<code>Trajectory</code>](#Trajectory)  
**Returns**: <code>number</code> - value of duration at parameter s  
**Brief**: Get duration at real index  
**Details**: The time is made continuous by using linear interpolation between the steps in trajectory.
The real index is the curvilinear abscissa.  

| Param | Type | Description |
| --- | --- | --- |
| s | <code>number</code> | curvilinear abscissa, real between 0 and the number of point pairs in trajectory |

<a name="Trajectory+duration"></a>

### trajectory.duration(i) ⇒ <code>number</code>
**Kind**: instance method of [<code>Trajectory</code>](#Trajectory)  
**Returns**: <code>number</code> - value of duration at index i  
**Brief**: Get duration at integer index  
**Details**: The duration is the partial sum of the steps  

| Param | Type | Description |
| --- | --- | --- |
| i | <code>number</code> | index of point pair |

<a name="Trajectory+get"></a>

### trajectory.get(i) ⇒ <code>PointPair</code>
**Kind**: instance method of [<code>Trajectory</code>](#Trajectory)  
**Returns**: <code>PointPair</code> - position at index i  
**Brief**: Get position at integer index  

| Param | Type | Description |
| --- | --- | --- |
| i | <code>number</code> | index of point pair |

<a name="Trajectory+add"></a>

### trajectory.add(pair, step) ⇒ [<code>Trajectory</code>](#Trajectory)
**Kind**: instance method of [<code>Trajectory</code>](#Trajectory)  
**Returns**: [<code>Trajectory</code>](#Trajectory) - reference to this  
**Brief**: Add a new point pair to the trajectory  

| Param | Type | Description |
| --- | --- | --- |
| pair | <code>PointPair</code> | position point pair |
| step | <code>number</code> \| <code>undefined</code> | time step elapsed between last position |

<a name="Trajectory+clear"></a>

### trajectory.clear() ⇒ [<code>Trajectory</code>](#Trajectory)
**Kind**: instance method of [<code>Trajectory</code>](#Trajectory)  
**Returns**: [<code>Trajectory</code>](#Trajectory) - reference to this  
**Brief**: Clears the trajectory  
**Details**: Removes all pairs at steps  
<a name="Trajectory.cstStep"></a>

### Trajectory.cstStep(pairs, step) ⇒ [<code>Trajectory</code>](#Trajectory)
**Kind**: static method of [<code>Trajectory</code>](#Trajectory)  
**Returns**: [<code>Trajectory</code>](#Trajectory) - newly created trajectory  
**Brief**: Constant step trajectory  

| Param | Type | Description |
| --- | --- | --- |
| pairs | <code>Array</code> | array storing position of the object as a PointPair |
| step | <code>number</code> | time step between each position |

<a name="Trajectory.cstOrigin"></a>

### Trajectory.cstOrigin(vectors, origin, step) ⇒ [<code>Trajectory</code>](#Trajectory)
**Kind**: static method of [<code>Trajectory</code>](#Trajectory)  
**Returns**: [<code>Trajectory</code>](#Trajectory) - newly created trajectory  
**Brief**: Constant origin trajectory  
**Details**: The trajectory can also have a constant time step  

| Param | Type | Description |
| --- | --- | --- |
| vectors | <code>Array</code> | storing position of the object as a Vector3 |
| origin | <code>Vector3</code> | origin to use all along the trajectory |
| step | <code>Array</code> \| <code>number</code> | time step between each position |

