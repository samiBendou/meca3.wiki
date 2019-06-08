<a name="Trajectory"></a>

## Trajectory
**Kind**: global class  
**Brief**: trajectory of a mobile  
**Details**: `Trajectory` class represents the trajectory of a _mobile_ from the point of view of a moving _observer_.

Construct a trajectory by giving an array of _sample_ `PointPair`representing the successive position of the mobile
over time.

You can also specify the time step between each successive positions.

Will we use the notion of _curvilinear abscissa_ defined as real number `s` which can evolve between `0` and `1`

#### Features

- **Continuous representation** of the trajectory at any given real time by linear interpolation.

- **Variable** and **constant time step** modes

- Extend all **geometrical transformation** of `PointPair`  
**Author**: samiBendou  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| first | <code>PointPair</code> | initial position of the mobile |
| last | <code>PointPair</code> | final position of the mobile |
| nexto | <code>PointPair</code> | position of the mobile next to last |
| length | <code>number</code> | total length of the trajectory |
| origins | <code>Array</code> | array of `Vector3` containing all the successive observer positions |
| absolute | <code>Array</code> | array of `Vector3` containing all the successive mobile absolute positions |
| relative | <code>Array</code> | array of `Vector3` containing all the successive mobile relative positions |


* [Trajectory](#Trajectory)
    * _instance_
        * [.at(s)](#Trajectory+at) ⇒ <code>PointPair</code>
        * [.t(s)](#Trajectory+t) ⇒ <code>number</code>
        * [.get(i)](#Trajectory+get) ⇒ <code>PointPair</code>
        * [.duration([i])](#Trajectory+duration) ⇒ <code>number</code>
        * [.add(pair, [dt])](#Trajectory+add) ⇒ [<code>Trajectory</code>](#Trajectory)
        * [.clear()](#Trajectory+clear) ⇒ [<code>Trajectory</code>](#Trajectory)
    * _static_
        * [.zeros(u, size, dt)](#Trajectory.zeros) ⇒ [<code>Trajectory</code>](#Trajectory)
        * [.discrete(vectors, dt, origin)](#Trajectory.discrete) ⇒ [<code>Trajectory</code>](#Trajectory)
        * [.linear(count, [dt], v, origin)](#Trajectory.linear) ⇒ [<code>Trajectory</code>](#Trajectory)
        * [.rotational([dt], cos, sin, axis, origin)](#Trajectory.rotational) ⇒ [<code>Trajectory</code>](#Trajectory)
        * [.elliptic([dt], a, b, axis, origin)](#Trajectory.elliptic) ⇒ [<code>Trajectory</code>](#Trajectory)
        * [.circular([dt], radius, axis, origin)](#Trajectory.circular) ⇒ [<code>Trajectory</code>](#Trajectory)
        * [.hyperbolic([dt], a, b, axis, origin)](#Trajectory.hyperbolic) ⇒ [<code>Trajectory</code>](#Trajectory)

<a name="Trajectory+at"></a>

### trajectory.at(s) ⇒ <code>PointPair</code>
**Kind**: instance method of [<code>Trajectory</code>](#Trajectory)  
**Returns**: <code>PointPair</code> - value of position at curvilinear abscissa  
**Brief**: position at curvilinear abscissa  

| Param | Type | Description |
| --- | --- | --- |
| s | <code>number</code> | curvilinear abscissa |

<a name="Trajectory+t"></a>

### trajectory.t(s) ⇒ <code>number</code>
**Kind**: instance method of [<code>Trajectory</code>](#Trajectory)  
**Returns**: <code>number</code> - value of duration at curvilinear abscissa  
**Brief**: duration at curvilinear abscissa  
**Details**: Time elapsed since the beginning of the movement.  

| Param | Type | Description |
| --- | --- | --- |
| s | <code>number</code> | curvilinear abscissa |

<a name="Trajectory+get"></a>

### trajectory.get(i) ⇒ <code>PointPair</code>
**Kind**: instance method of [<code>Trajectory</code>](#Trajectory)  
**Returns**: <code>PointPair</code> - position at index `i`  
**Brief**: position at integer index  

| Param | Type | Description |
| --- | --- | --- |
| i | <code>number</code> | number of samples to count |

<a name="Trajectory+duration"></a>

### trajectory.duration([i]) ⇒ <code>number</code>
**Kind**: instance method of [<code>Trajectory</code>](#Trajectory)  
**Returns**: <code>number</code> - value of duration at index `i`  
**Brief**: duration at integer index  
**Details**: Time elapsed since the beginning of the movement.  

| Param | Type | Description |
| --- | --- | --- |
| [i] | <code>number</code> | number of samples to count |

<a name="Trajectory+add"></a>

### trajectory.add(pair, [dt]) ⇒ [<code>Trajectory</code>](#Trajectory)
**Kind**: instance method of [<code>Trajectory</code>](#Trajectory)  
**Returns**: [<code>Trajectory</code>](#Trajectory) - reference to `this`  
**Brief**: add a new position to the trajectory  
**Details**: If you let `dt` undefined, then the method will take the last added step if it exists.  

| Param | Type | Description |
| --- | --- | --- |
| pair | <code>PointPair</code> | position of the mobile |
| [dt] | <code>number</code> | time step elapsed since `last` position |

<a name="Trajectory+clear"></a>

### trajectory.clear() ⇒ [<code>Trajectory</code>](#Trajectory)
**Kind**: instance method of [<code>Trajectory</code>](#Trajectory)  
**Returns**: [<code>Trajectory</code>](#Trajectory) - reference to `this`  
**Brief**: clears the trajectory  
**Details**: Removes all pairs and steps.  
<a name="Trajectory.zeros"></a>

### Trajectory.zeros(u, size, dt) ⇒ [<code>Trajectory</code>](#Trajectory)
**Kind**: static method of [<code>Trajectory</code>](#Trajectory)  
**Returns**: [<code>Trajectory</code>](#Trajectory) - new instance of trajectory  
**Brief**: generates an immobile trajectory  
**Details**: Observer and mobile positions are equal  

| Param | Type | Description |
| --- | --- | --- |
| u | <code>Vector3</code> |  |
| size | <code>number</code> | number of elements in trajectory |
| dt | <code>Array</code> \| <code>number</code> | time step between each position |

<a name="Trajectory.discrete"></a>

### Trajectory.discrete(vectors, dt, origin) ⇒ [<code>Trajectory</code>](#Trajectory)
**Kind**: static method of [<code>Trajectory</code>](#Trajectory)  
**Returns**: [<code>Trajectory</code>](#Trajectory) - new instance of trajectory  
**Brief**: trajectory from array of position vectors  
**Details**: The observer is considered as immobile.  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| vectors | <code>Array</code> |  | successive absolute positions of the mobile as `Vector3` |
| dt | <code>Array</code> \| <code>number</code> | <code>1</code> | time step between each position |
| origin | <code>Vector3</code> |  | observer's position |

<a name="Trajectory.linear"></a>

### Trajectory.linear(count, [dt], v, origin) ⇒ [<code>Trajectory</code>](#Trajectory)
**Kind**: static method of [<code>Trajectory</code>](#Trajectory)  
**Returns**: [<code>Trajectory</code>](#Trajectory) - value of linear trajectory  
**Brief**: linear trajectory  
**Details**: Computes a linear trajectory starting from the given `origin` with director coefficient `v`.
The observer is considered as immobile  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| count | <code>Number</code> |  | number of samples |
| [dt] | <code>number</code> | <code>1</code> | sampling step |
| v | <code>Vector3</code> |  | director coefficient |
| origin | <code>Vector3</code> |  | observer's position |

<a name="Trajectory.rotational"></a>

### Trajectory.rotational([dt], cos, sin, axis, origin) ⇒ [<code>Trajectory</code>](#Trajectory)
**Kind**: static method of [<code>Trajectory</code>](#Trajectory)  
**Returns**: [<code>Trajectory</code>](#Trajectory) - value of circular trajectory  
**Brief**: trajectory with given polar metric  
**Details**: The polar metric is set by giving `cos` and `sin` function. An appropriated rotation `Matrix3` is
then created.

The trajectory is computed by performing successive infinitesimal rotations of a unit vector around the given `axis`.
Then the positions are scaled and translate so the norm of the unit vector is multiplied by `a` and the trajectory
has the right origin..  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [dt] | <code>number</code> | <code>1</code> | sampling step |
| cos | <code>function</code> |  | `x` polar metric of the rotation |
| sin | <code>function</code> |  | `y` polar metric of the rotation |
| axis | <code>Vector3</code> |  | axis of rotation |
| origin | <code>Vector3</code> |  | origin of the circle |

<a name="Trajectory.elliptic"></a>

### Trajectory.elliptic([dt], a, b, axis, origin) ⇒ [<code>Trajectory</code>](#Trajectory)
**Kind**: static method of [<code>Trajectory</code>](#Trajectory)  
**Returns**: [<code>Trajectory</code>](#Trajectory) - value of circular trajectory  
**Brief**: elliptic trajectory  
**Details**: The observer is considered as immobile  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [dt] | <code>number</code> | <code>1</code> | sampling step |
| a | <code>number</code> | <code>1</code> | major axis |
| b | <code>number</code> | <code>1</code> | minor axis |
| axis | <code>Vector3</code> |  | axis of rotation |
| origin | <code>Vector3</code> |  | origin of the circle |

<a name="Trajectory.circular"></a>

### Trajectory.circular([dt], radius, axis, origin) ⇒ [<code>Trajectory</code>](#Trajectory)
**Kind**: static method of [<code>Trajectory</code>](#Trajectory)  
**Returns**: [<code>Trajectory</code>](#Trajectory) - value of circular trajectory  
**Brief**: circular trajectory  
**Details**: The observer is considered as immobile  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [dt] | <code>number</code> | <code>1</code> | sampling step |
| radius | <code>number</code> | <code>1</code> | radius of the circle |
| axis | <code>Vector3</code> |  | axis of rotation |
| origin | <code>Vector3</code> |  | origin of the circle |

<a name="Trajectory.hyperbolic"></a>

### Trajectory.hyperbolic([dt], a, b, axis, origin) ⇒ [<code>Trajectory</code>](#Trajectory)
**Kind**: static method of [<code>Trajectory</code>](#Trajectory)  
**Returns**: [<code>Trajectory</code>](#Trajectory) - value of circular trajectory  
**Brief**: hyperbolic trajectory  
**Details**: The observer is considered as immobile  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [dt] | <code>number</code> | <code>1</code> | sampling step |
| a | <code>number</code> | <code>1</code> | major axis |
| b | <code>number</code> | <code>1</code> | minor axis |
| axis | <code>Vector3</code> |  | axis of rotation |
| origin | <code>Vector3</code> |  | origin of the circle |

