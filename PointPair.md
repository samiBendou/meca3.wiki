## Classes

<dl>
<dt><a href="#PointPair">PointPair</a></dt>
<dd></dd>
<dt><a href="#PointPair">PointPair</a></dt>
<dd></dd>
</dl>

<a name="PointPair"></a>

## PointPair
**Kind**: global class  
**Date**: 09/05/2019  
**Brief**: Represents a couple of points  
**Details**: A PointPair can be represented as a pair of points, the observer and the mobile.
Each point is represented by a Vector3.

The origin object is the absolute position of the observer of the trajectory.
The vector object is the absolute position of the mobile of the trajectory.

PointPair class is designed to perform geometrical transformation on the segment joining the two points.

PointPair class allows to manipulate relative coordinates of the mobile using the .relative property.  
**Author**: samiBendou sbdh75@gmail.com  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| relative | <code>Vector3</code> | relative coordinates of the mobile |
| length | <code>number</code> | distance between the two points. When the length is changed, only the mobile position is changed. |


* [PointPair](#PointPair)
    * [new PointPair(vector, origin)](#new_PointPair_new)
    * _instance_
        * [.translate(vector)](#PointPair+translate) ⇒ [<code>PointPair</code>](#PointPair)
        * [.homothetic(scalar)](#PointPair+homothetic) ⇒ [<code>PointPair</code>](#PointPair)
        * [.transform(matrix)](#PointPair+transform) ⇒ [<code>PointPair</code>](#PointPair)
        * [.affine(matrix, vector)](#PointPair+affine) ⇒ [<code>PointPair</code>](#PointPair)
    * _static_
        * [.zeros(u)](#PointPair.zeros) ⇒ [<code>PointPair</code>](#PointPair)
        * [.vect(u)](#PointPair.vect) ⇒ [<code>PointPair</code>](#PointPair)

<a name="new_PointPair_new"></a>

### new PointPair(vector, origin)

| Param | Type | Description |
| --- | --- | --- |
| vector | <code>Vector3</code> | absolute coordinates of the mobile. |
| origin | <code>Vector3</code> | absolute coordinates the origin point. |

<a name="PointPair+translate"></a>

### pointPair.translate(vector) ⇒ [<code>PointPair</code>](#PointPair)
**Kind**: instance method of [<code>PointPair</code>](#PointPair)  
**Returns**: [<code>PointPair</code>](#PointPair) - reference to this  
**Brief**: Translate a point pair  

| Param | Type | Description |
| --- | --- | --- |
| vector | <code>Vector3</code> | translation vector |

<a name="PointPair+homothetic"></a>

### pointPair.homothetic(scalar) ⇒ [<code>PointPair</code>](#PointPair)
**Kind**: instance method of [<code>PointPair</code>](#PointPair)  
**Returns**: [<code>PointPair</code>](#PointPair) - reference to this  
**Brief**: Homothetic transformation of the point pair  
**Details**: a homothetic transformation is a scalar multiplication of the
of the two points contained in the point pair  

| Param | Type | Description |
| --- | --- | --- |
| scalar | <code>Vector3</code> | translation vector |

<a name="PointPair+transform"></a>

### pointPair.transform(matrix) ⇒ [<code>PointPair</code>](#PointPair)
**Kind**: instance method of [<code>PointPair</code>](#PointPair)  
**Returns**: [<code>PointPair</code>](#PointPair) - reference to this  
**Brief**: Matrix transformation of the point pair  

| Param | Type | Description |
| --- | --- | --- |
| matrix | <code>Matrix3</code> | transformation matrix |

<a name="PointPair+affine"></a>

### pointPair.affine(matrix, vector) ⇒ [<code>PointPair</code>](#PointPair)
**Kind**: instance method of [<code>PointPair</code>](#PointPair)  
**Returns**: [<code>PointPair</code>](#PointPair) - reference to this  
**Brief**: Affine transfoËrmation of the point pair  

| Param | Type | Description |
| --- | --- | --- |
| matrix | <code>Matrix3</code> | transformation matrix |
| vector | <code>Matrix3</code> | translation vector |

<a name="PointPair.zeros"></a>

### PointPair.zeros(u) ⇒ [<code>PointPair</code>](#PointPair)
**Kind**: static method of [<code>PointPair</code>](#PointPair)  
**Returns**: [<code>PointPair</code>](#PointPair) - newly created point pair  
**Brief**: point pair of length 0  

| Param | Description |
| --- | --- |
| u | absolution position of the point pair |

<a name="PointPair.vect"></a>

### PointPair.vect(u) ⇒ [<code>PointPair</code>](#PointPair)
**Kind**: static method of [<code>PointPair</code>](#PointPair)  
**Returns**: [<code>PointPair</code>](#PointPair) - newly created point pair  
**Brief**: point pair by providing the mobile only  
**Details**: origin is set to 0. The point pair represents only a vector  

| Param | Type | Description |
| --- | --- | --- |
| u | <code>Vector3</code> | absolute position of the mobile |

<a name="PointPair"></a>

## PointPair
**Kind**: global class  
**Brief**: Construct a PointPair with given mobile and origin  

* [PointPair](#PointPair)
    * [new PointPair(vector, origin)](#new_PointPair_new)
    * _instance_
        * [.translate(vector)](#PointPair+translate) ⇒ [<code>PointPair</code>](#PointPair)
        * [.homothetic(scalar)](#PointPair+homothetic) ⇒ [<code>PointPair</code>](#PointPair)
        * [.transform(matrix)](#PointPair+transform) ⇒ [<code>PointPair</code>](#PointPair)
        * [.affine(matrix, vector)](#PointPair+affine) ⇒ [<code>PointPair</code>](#PointPair)
    * _static_
        * [.zeros(u)](#PointPair.zeros) ⇒ [<code>PointPair</code>](#PointPair)
        * [.vect(u)](#PointPair.vect) ⇒ [<code>PointPair</code>](#PointPair)

<a name="new_PointPair_new"></a>

### new PointPair(vector, origin)

| Param | Type | Description |
| --- | --- | --- |
| vector | <code>Vector3</code> | absolute coordinates of the mobile. |
| origin | <code>Vector3</code> | absolute coordinates the origin point. |

<a name="PointPair+translate"></a>

### pointPair.translate(vector) ⇒ [<code>PointPair</code>](#PointPair)
**Kind**: instance method of [<code>PointPair</code>](#PointPair)  
**Returns**: [<code>PointPair</code>](#PointPair) - reference to this  
**Brief**: Translate a point pair  

| Param | Type | Description |
| --- | --- | --- |
| vector | <code>Vector3</code> | translation vector |

<a name="PointPair+homothetic"></a>

### pointPair.homothetic(scalar) ⇒ [<code>PointPair</code>](#PointPair)
**Kind**: instance method of [<code>PointPair</code>](#PointPair)  
**Returns**: [<code>PointPair</code>](#PointPair) - reference to this  
**Brief**: Homothetic transformation of the point pair  
**Details**: a homothetic transformation is a scalar multiplication of the
of the two points contained in the point pair  

| Param | Type | Description |
| --- | --- | --- |
| scalar | <code>Vector3</code> | translation vector |

<a name="PointPair+transform"></a>

### pointPair.transform(matrix) ⇒ [<code>PointPair</code>](#PointPair)
**Kind**: instance method of [<code>PointPair</code>](#PointPair)  
**Returns**: [<code>PointPair</code>](#PointPair) - reference to this  
**Brief**: Matrix transformation of the point pair  

| Param | Type | Description |
| --- | --- | --- |
| matrix | <code>Matrix3</code> | transformation matrix |

<a name="PointPair+affine"></a>

### pointPair.affine(matrix, vector) ⇒ [<code>PointPair</code>](#PointPair)
**Kind**: instance method of [<code>PointPair</code>](#PointPair)  
**Returns**: [<code>PointPair</code>](#PointPair) - reference to this  
**Brief**: Affine transfoËrmation of the point pair  

| Param | Type | Description |
| --- | --- | --- |
| matrix | <code>Matrix3</code> | transformation matrix |
| vector | <code>Matrix3</code> | translation vector |

<a name="PointPair.zeros"></a>

### PointPair.zeros(u) ⇒ [<code>PointPair</code>](#PointPair)
**Kind**: static method of [<code>PointPair</code>](#PointPair)  
**Returns**: [<code>PointPair</code>](#PointPair) - newly created point pair  
**Brief**: point pair of length 0  

| Param | Description |
| --- | --- |
| u | absolution position of the point pair |

<a name="PointPair.vect"></a>

### PointPair.vect(u) ⇒ [<code>PointPair</code>](#PointPair)
**Kind**: static method of [<code>PointPair</code>](#PointPair)  
**Returns**: [<code>PointPair</code>](#PointPair) - newly created point pair  
**Brief**: point pair by providing the mobile only  
**Details**: origin is set to 0. The point pair represents only a vector  

| Param | Type | Description |
| --- | --- | --- |
| u | <code>Vector3</code> | absolute position of the mobile |

