## Classes

<dl>
<dt><a href="#Matrix3">Matrix3</a></dt>
<dd></dd>
<dt><a href="#Matrix3">Matrix3</a></dt>
<dd></dd>
</dl>

<a name="Matrix3"></a>

## Matrix3
**Kind**: global class  
**Date**: 09/05/2019  
**Brief**: Representation of 3x3 matrices  
**Details**: The matrix is stored in memory as an aggregation of three Vector3 rows : x, y, z.

         Access a component of the matrix using the following syntax : m.i.j where
         both i and j e be equal to x, y or z. eg m.x.x or m.y.z

         Matrix3 class extends vector space operations from Vector3 and provide other
         matrix related algebraical operations.

         Matrix3 class is designed to provide fast inversion, product and determinant
         computation.

         It provides many generators and especially for rotation matrices.  
**Author**: samiBendou sbdh75@gmail.com  

* [Matrix3](#Matrix3)
    * _instance_
        * [.trans](#Matrix3+trans) ⇒ [<code>Matrix3</code>](#Matrix3)
        * [.det](#Matrix3+det) ⇒ <code>number</code>
        * [.inv](#Matrix3+inv) ⇒ [<code>Matrix3</code>](#Matrix3)
        * [.prod(m)](#Matrix3+prod) ⇒ [<code>Matrix3</code>](#Matrix3)
        * [.map(u)](#Matrix3+map) ⇒ <code>Vector3</code>
    * _static_
        * [.eye](#Matrix3.eye) ⇒ [<code>Matrix3</code>](#Matrix3)
        * [.scal(s)](#Matrix3.scal) ⇒ [<code>Matrix3</code>](#Matrix3)
        * [.e(i, j)](#Matrix3.e) ⇒ [<code>Matrix3</code>](#Matrix3)
        * [.prod(matrices)](#Matrix3.prod) ⇒ [<code>Matrix3</code>](#Matrix3)
        * [.rotX(theta)](#Matrix3.rotX) ⇒ [<code>Matrix3</code>](#Matrix3)
        * [.rotY(theta)](#Matrix3.rotY) ⇒ [<code>Matrix3</code>](#Matrix3)
        * [.rotZ(theta)](#Matrix3.rotZ) ⇒ [<code>Matrix3</code>](#Matrix3)
        * [.rot(theta)](#Matrix3.rot) ⇒ [<code>Matrix3</code>](#Matrix3)
        * [.fromArray(arr)](#Matrix3.fromArray) ⇒ [<code>Matrix3</code>](#Matrix3)
        * [.tens(u)](#Matrix3.tens) ⇒ [<code>Matrix3</code>](#Matrix3)
        * [.makeAffine(m, v)](#Matrix3.makeAffine) ⇒ <code>function</code>

<a name="Matrix3+trans"></a>

### matrix3.trans ⇒ [<code>Matrix3</code>](#Matrix3)
**Kind**: instance property of [<code>Matrix3</code>](#Matrix3)  
**Returns**: [<code>Matrix3</code>](#Matrix3) - value of the transposed matrix  
**Brief**: Transpose the matrix  
<a name="Matrix3+det"></a>

### matrix3.det ⇒ <code>number</code>
**Kind**: instance property of [<code>Matrix3</code>](#Matrix3)  
**Returns**: <code>number</code> - value of the determinant  
**Brief**: Determinant of a matrix  
<a name="Matrix3+inv"></a>

### matrix3.inv ⇒ [<code>Matrix3</code>](#Matrix3)
**Kind**: instance property of [<code>Matrix3</code>](#Matrix3)  
**Returns**: [<code>Matrix3</code>](#Matrix3) - value of the inverse matrix  
**Brief**: Inverse of a matrix  
**Details**: returns a NaN matrix when the determinant is 0  
<a name="Matrix3+prod"></a>

### matrix3.prod(m) ⇒ [<code>Matrix3</code>](#Matrix3)
**Kind**: instance method of [<code>Matrix3</code>](#Matrix3)  
**Returns**: [<code>Matrix3</code>](#Matrix3) - value of the product  
**Brief**: Product between two matrix  

| Param | Type | Description |
| --- | --- | --- |
| m | [<code>Matrix3</code>](#Matrix3) | matrix to multiply |

<a name="Matrix3+map"></a>

### matrix3.map(u) ⇒ <code>Vector3</code>
**Kind**: instance method of [<code>Matrix3</code>](#Matrix3)  
**Returns**: <code>Vector3</code> - value of linear mapping  
**Brief**: Product between matrix and vector  
**Details**: Also called linear mapping between matrix and vector  

| Param | Type | Description |
| --- | --- | --- |
| u | <code>Vector3</code> | vector to multiply |

<a name="Matrix3.eye"></a>

### Matrix3.eye ⇒ [<code>Matrix3</code>](#Matrix3)
**Kind**: static property of [<code>Matrix3</code>](#Matrix3)  
**Returns**: [<code>Matrix3</code>](#Matrix3) - value of identity matrix  
**Brief**: Identity matrix  
**Details**: Diagonal matrix filled with 1  
<a name="Matrix3.scal"></a>

### Matrix3.scal(s) ⇒ [<code>Matrix3</code>](#Matrix3)
**Kind**: static method of [<code>Matrix3</code>](#Matrix3)  
**Returns**: [<code>Matrix3</code>](#Matrix3) - value of scalar matrix  
**Brief**: Scalar matrix  
**Details**: Diagonal matrix filled with a single value  

| Param | Type | Description |
| --- | --- | --- |
| s | <code>number</code> | scalar value |

<a name="Matrix3.e"></a>

### Matrix3.e(i, j) ⇒ [<code>Matrix3</code>](#Matrix3)
**Kind**: static method of [<code>Matrix3</code>](#Matrix3)  
**Returns**: [<code>Matrix3</code>](#Matrix3) - value of canonical matrix  
**Brief**: Canonical matrix  
**Details**: Matrix with 0 everywhere except in i, j position  

| Param | Type | Description |
| --- | --- | --- |
| i | <code>number</code> | row index of 1 |
| j | <code>number</code> | column index of 1 |

<a name="Matrix3.prod"></a>

### Matrix3.prod(matrices) ⇒ [<code>Matrix3</code>](#Matrix3)
**Kind**: static method of [<code>Matrix3</code>](#Matrix3)  
**Returns**: [<code>Matrix3</code>](#Matrix3) - value of the product  
**Details**: Product of the matrices in array  
**Details**: The product is performed in the same order of the elements in the array  

| Param | Type | Description |
| --- | --- | --- |
| matrices | <code>Array</code> | array of Vector3 |

<a name="Matrix3.rotX"></a>

### Matrix3.rotX(theta) ⇒ [<code>Matrix3</code>](#Matrix3)
**Kind**: static method of [<code>Matrix3</code>](#Matrix3)  
**Returns**: [<code>Matrix3</code>](#Matrix3) - Value of rotation matrix for specified angle  
**Brief**: rotation matrix of axis (0, ex)  
**Details**: anticlockwise rotation  

| Param | Type | Description |
| --- | --- | --- |
| theta | <code>number</code> | angle of rotation |

<a name="Matrix3.rotY"></a>

### Matrix3.rotY(theta) ⇒ [<code>Matrix3</code>](#Matrix3)
**Kind**: static method of [<code>Matrix3</code>](#Matrix3)  
**Returns**: [<code>Matrix3</code>](#Matrix3) - Value of rotation matrix for specified angle  
**Brief**: rotation matrix of axis (0, ey)  
**Details**: anticlockwise rotation  

| Param | Type | Description |
| --- | --- | --- |
| theta | <code>number</code> | angle of rotation |

<a name="Matrix3.rotZ"></a>

### Matrix3.rotZ(theta) ⇒ [<code>Matrix3</code>](#Matrix3)
**Kind**: static method of [<code>Matrix3</code>](#Matrix3)  
**Returns**: [<code>Matrix3</code>](#Matrix3) - Value of rotation matrix for specified angle  
**Brief**: rotation matrix of axis (0, ez)  
**Details**: anticlockwise rotation  

| Param | Type | Description |
| --- | --- | --- |
| theta | <code>number</code> | angle of rotation |

<a name="Matrix3.rot"></a>

### Matrix3.rot(theta) ⇒ [<code>Matrix3</code>](#Matrix3)
**Kind**: static method of [<code>Matrix3</code>](#Matrix3)  
**Returns**: [<code>Matrix3</code>](#Matrix3) - Value of rotation matrix for specified angle  
**Brief**: rotation matrix with specified axis and angle  
**Details**: anticlockwise rotation  

| Param | Type | Description |
| --- | --- | --- |
| theta | <code>number</code> | angle of rotation |

<a name="Matrix3.fromArray"></a>

### Matrix3.fromArray(arr) ⇒ [<code>Matrix3</code>](#Matrix3)
**Kind**: static method of [<code>Matrix3</code>](#Matrix3)  
**Returns**: [<code>Matrix3</code>](#Matrix3) - newly created matrix  
**Brief**: Create a matrix with given array  

| Param | Type | Description |
| --- | --- | --- |
| arr | <code>Array</code> | bi-dimensional array containing rows of the matrix |

<a name="Matrix3.tens"></a>

### Matrix3.tens(u) ⇒ [<code>Matrix3</code>](#Matrix3)
**Kind**: static method of [<code>Matrix3</code>](#Matrix3)  
**Returns**: [<code>Matrix3</code>](#Matrix3) - value of the matrix product  
**Brief**: tensor product of a vector against itself  
**Details**: tensor product is the matrix obtained from two vectors
         such that mij = ui * vj  

| Param | Type | Description |
| --- | --- | --- |
| u | <code>Vector3</code> | vector to transform |

<a name="Matrix3.makeAffine"></a>

### Matrix3.makeAffine(m, v) ⇒ <code>function</code>
**Kind**: static method of [<code>Matrix3</code>](#Matrix3)  
**Brief**: Creates an affine transformation of the vector  
**Details**: Generates a Javascript function that returns the affine transform of the vector  

| Param | Type | Description |
| --- | --- | --- |
| m | [<code>Matrix3</code>](#Matrix3) | matrix of the affine transform |
| v | <code>Vector3</code> | vector of the affine transform |

<a name="Matrix3"></a>

## Matrix3
**Kind**: global class  
**Brief**: Construct a matrix by explicitly giving components  
**Details**: The component are ordered as rows, eg. Matrix3(1, 2, 3) fills the first row with (1 2 3)  

* [Matrix3](#Matrix3)
    * _instance_
        * [.trans](#Matrix3+trans) ⇒ [<code>Matrix3</code>](#Matrix3)
        * [.det](#Matrix3+det) ⇒ <code>number</code>
        * [.inv](#Matrix3+inv) ⇒ [<code>Matrix3</code>](#Matrix3)
        * [.prod(m)](#Matrix3+prod) ⇒ [<code>Matrix3</code>](#Matrix3)
        * [.map(u)](#Matrix3+map) ⇒ <code>Vector3</code>
    * _static_
        * [.eye](#Matrix3.eye) ⇒ [<code>Matrix3</code>](#Matrix3)
        * [.scal(s)](#Matrix3.scal) ⇒ [<code>Matrix3</code>](#Matrix3)
        * [.e(i, j)](#Matrix3.e) ⇒ [<code>Matrix3</code>](#Matrix3)
        * [.prod(matrices)](#Matrix3.prod) ⇒ [<code>Matrix3</code>](#Matrix3)
        * [.rotX(theta)](#Matrix3.rotX) ⇒ [<code>Matrix3</code>](#Matrix3)
        * [.rotY(theta)](#Matrix3.rotY) ⇒ [<code>Matrix3</code>](#Matrix3)
        * [.rotZ(theta)](#Matrix3.rotZ) ⇒ [<code>Matrix3</code>](#Matrix3)
        * [.rot(theta)](#Matrix3.rot) ⇒ [<code>Matrix3</code>](#Matrix3)
        * [.fromArray(arr)](#Matrix3.fromArray) ⇒ [<code>Matrix3</code>](#Matrix3)
        * [.tens(u)](#Matrix3.tens) ⇒ [<code>Matrix3</code>](#Matrix3)
        * [.makeAffine(m, v)](#Matrix3.makeAffine) ⇒ <code>function</code>

<a name="Matrix3+trans"></a>

### matrix3.trans ⇒ [<code>Matrix3</code>](#Matrix3)
**Kind**: instance property of [<code>Matrix3</code>](#Matrix3)  
**Returns**: [<code>Matrix3</code>](#Matrix3) - value of the transposed matrix  
**Brief**: Transpose the matrix  
<a name="Matrix3+det"></a>

### matrix3.det ⇒ <code>number</code>
**Kind**: instance property of [<code>Matrix3</code>](#Matrix3)  
**Returns**: <code>number</code> - value of the determinant  
**Brief**: Determinant of a matrix  
<a name="Matrix3+inv"></a>

### matrix3.inv ⇒ [<code>Matrix3</code>](#Matrix3)
**Kind**: instance property of [<code>Matrix3</code>](#Matrix3)  
**Returns**: [<code>Matrix3</code>](#Matrix3) - value of the inverse matrix  
**Brief**: Inverse of a matrix  
**Details**: returns a NaN matrix when the determinant is 0  
<a name="Matrix3+prod"></a>

### matrix3.prod(m) ⇒ [<code>Matrix3</code>](#Matrix3)
**Kind**: instance method of [<code>Matrix3</code>](#Matrix3)  
**Returns**: [<code>Matrix3</code>](#Matrix3) - value of the product  
**Brief**: Product between two matrix  

| Param | Type | Description |
| --- | --- | --- |
| m | [<code>Matrix3</code>](#Matrix3) | matrix to multiply |

<a name="Matrix3+map"></a>

### matrix3.map(u) ⇒ <code>Vector3</code>
**Kind**: instance method of [<code>Matrix3</code>](#Matrix3)  
**Returns**: <code>Vector3</code> - value of linear mapping  
**Brief**: Product between matrix and vector  
**Details**: Also called linear mapping between matrix and vector  

| Param | Type | Description |
| --- | --- | --- |
| u | <code>Vector3</code> | vector to multiply |

<a name="Matrix3.eye"></a>

### Matrix3.eye ⇒ [<code>Matrix3</code>](#Matrix3)
**Kind**: static property of [<code>Matrix3</code>](#Matrix3)  
**Returns**: [<code>Matrix3</code>](#Matrix3) - value of identity matrix  
**Brief**: Identity matrix  
**Details**: Diagonal matrix filled with 1  
<a name="Matrix3.scal"></a>

### Matrix3.scal(s) ⇒ [<code>Matrix3</code>](#Matrix3)
**Kind**: static method of [<code>Matrix3</code>](#Matrix3)  
**Returns**: [<code>Matrix3</code>](#Matrix3) - value of scalar matrix  
**Brief**: Scalar matrix  
**Details**: Diagonal matrix filled with a single value  

| Param | Type | Description |
| --- | --- | --- |
| s | <code>number</code> | scalar value |

<a name="Matrix3.e"></a>

### Matrix3.e(i, j) ⇒ [<code>Matrix3</code>](#Matrix3)
**Kind**: static method of [<code>Matrix3</code>](#Matrix3)  
**Returns**: [<code>Matrix3</code>](#Matrix3) - value of canonical matrix  
**Brief**: Canonical matrix  
**Details**: Matrix with 0 everywhere except in i, j position  

| Param | Type | Description |
| --- | --- | --- |
| i | <code>number</code> | row index of 1 |
| j | <code>number</code> | column index of 1 |

<a name="Matrix3.prod"></a>

### Matrix3.prod(matrices) ⇒ [<code>Matrix3</code>](#Matrix3)
**Kind**: static method of [<code>Matrix3</code>](#Matrix3)  
**Returns**: [<code>Matrix3</code>](#Matrix3) - value of the product  
**Details**: Product of the matrices in array  
**Details**: The product is performed in the same order of the elements in the array  

| Param | Type | Description |
| --- | --- | --- |
| matrices | <code>Array</code> | array of Vector3 |

<a name="Matrix3.rotX"></a>

### Matrix3.rotX(theta) ⇒ [<code>Matrix3</code>](#Matrix3)
**Kind**: static method of [<code>Matrix3</code>](#Matrix3)  
**Returns**: [<code>Matrix3</code>](#Matrix3) - Value of rotation matrix for specified angle  
**Brief**: rotation matrix of axis (0, ex)  
**Details**: anticlockwise rotation  

| Param | Type | Description |
| --- | --- | --- |
| theta | <code>number</code> | angle of rotation |

<a name="Matrix3.rotY"></a>

### Matrix3.rotY(theta) ⇒ [<code>Matrix3</code>](#Matrix3)
**Kind**: static method of [<code>Matrix3</code>](#Matrix3)  
**Returns**: [<code>Matrix3</code>](#Matrix3) - Value of rotation matrix for specified angle  
**Brief**: rotation matrix of axis (0, ey)  
**Details**: anticlockwise rotation  

| Param | Type | Description |
| --- | --- | --- |
| theta | <code>number</code> | angle of rotation |

<a name="Matrix3.rotZ"></a>

### Matrix3.rotZ(theta) ⇒ [<code>Matrix3</code>](#Matrix3)
**Kind**: static method of [<code>Matrix3</code>](#Matrix3)  
**Returns**: [<code>Matrix3</code>](#Matrix3) - Value of rotation matrix for specified angle  
**Brief**: rotation matrix of axis (0, ez)  
**Details**: anticlockwise rotation  

| Param | Type | Description |
| --- | --- | --- |
| theta | <code>number</code> | angle of rotation |

<a name="Matrix3.rot"></a>

### Matrix3.rot(theta) ⇒ [<code>Matrix3</code>](#Matrix3)
**Kind**: static method of [<code>Matrix3</code>](#Matrix3)  
**Returns**: [<code>Matrix3</code>](#Matrix3) - Value of rotation matrix for specified angle  
**Brief**: rotation matrix with specified axis and angle  
**Details**: anticlockwise rotation  

| Param | Type | Description |
| --- | --- | --- |
| theta | <code>number</code> | angle of rotation |

<a name="Matrix3.fromArray"></a>

### Matrix3.fromArray(arr) ⇒ [<code>Matrix3</code>](#Matrix3)
**Kind**: static method of [<code>Matrix3</code>](#Matrix3)  
**Returns**: [<code>Matrix3</code>](#Matrix3) - newly created matrix  
**Brief**: Create a matrix with given array  

| Param | Type | Description |
| --- | --- | --- |
| arr | <code>Array</code> | bi-dimensional array containing rows of the matrix |

<a name="Matrix3.tens"></a>

### Matrix3.tens(u) ⇒ [<code>Matrix3</code>](#Matrix3)
**Kind**: static method of [<code>Matrix3</code>](#Matrix3)  
**Returns**: [<code>Matrix3</code>](#Matrix3) - value of the matrix product  
**Brief**: tensor product of a vector against itself  
**Details**: tensor product is the matrix obtained from two vectors
         such that mij = ui * vj  

| Param | Type | Description |
| --- | --- | --- |
| u | <code>Vector3</code> | vector to transform |

<a name="Matrix3.makeAffine"></a>

### Matrix3.makeAffine(m, v) ⇒ <code>function</code>
**Kind**: static method of [<code>Matrix3</code>](#Matrix3)  
**Brief**: Creates an affine transformation of the vector  
**Details**: Generates a Javascript function that returns the affine transform of the vector  

| Param | Type | Description |
| --- | --- | --- |
| m | [<code>Matrix3</code>](#Matrix3) | matrix of the affine transform |
| v | <code>Vector3</code> | vector of the affine transform |

