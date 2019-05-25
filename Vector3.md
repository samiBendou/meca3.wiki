    ## Classes
    
    <dl>
    <dt><a href="#Vector3">Vector3</a></dt>
    <dd></dd>
    <dt><a href="#Vector3">Vector3</a></dt>
    <dd></dd>
    </dl>
    
    <a name="Vector3"></a>
    
    ## Vector3
    **Kind**: global class  
    **Date**: 09/05/2019  
    **Brief**: Representation of 3D vectors  
    **Details**: The 3D vectors are stored by components using cartesian coordinates (x, y, z).
    
             Vector3 class allows to perform vector space operations between vectors (u + v, s * u).
             Operations are performed using a object-syntax eg. u.add(v), they e be chained eg. u.add(v).mul(s).
    
             Vector3 class provides setters and getters for cylindrical (r, theta, z)
             and spherical coordinates (r, theta, phi).
    
             Vector3 class is designed to provide many features related to geometry such
             as the angle of between two vector, the cross product.
    
             The Vector3 class provides vectors generator in a numpy-style syntax such as ones, zeros, ...
    
             We denote the canonical basis of 3D euclidean space ex, ey, ez such that :
                 - ex = (1, 0, 0), - ey = (0, 1, 0), - ez = (0, 0, 1)  
    **Author**: samiBendou sbdh75@gmail.com  
    **Properties**
    
    | Name | Type | Description |
    | --- | --- | --- |
    | r | <code>number</code> | length of this vector, also the r spherical coordinate |
    | theta | <code>number</code> | angle between ex and this vector in radians |
    | phi | <code>number</code> | angle between ez and this vector in radians |
    | rxy | <code>number</code> | length of the projection of this vector on the (ex, ey) plan |
    
    
    * [Vector3](#Vector3)
        * [new Vector3(x, y, z)](#new_Vector3_new)
        * _instance_
            * [.opp](#Vector3+opp) ⇒ [<code>Vector3</code>](#Vector3)
            * [.setRThetaPhi()](#Vector3+setRThetaPhi)
            * [.fill(s)](#Vector3+fill)
            * [.add(u)](#Vector3+add) ⇒ [<code>Vector3</code>](#Vector3)
            * [.sub(u)](#Vector3+sub) ⇒ [<code>Vector3</code>](#Vector3)
            * [.mul(s)](#Vector3+mul) ⇒ [<code>Vector3</code>](#Vector3)
            * [.div(s)](#Vector3+div) ⇒ [<code>Vector3</code>](#Vector3)
            * [.scal(u)](#Vector3+scal) ⇒ <code>number</code>
            * [.cross(u)](#Vector3+cross) ⇒ [<code>Vector3</code>](#Vector3)
            * [.dist(u)](#Vector3+dist) ⇒ <code>number</code>
            * [.angle(u)](#Vector3+angle) ⇒ <code>number</code>
            * [.cos(u)](#Vector3+cos) ⇒ <code>number</code>
            * [.sin(u)](#Vector3+sin) ⇒ <code>number</code>
            * [.tan(u)](#Vector3+tan) ⇒ <code>number</code>
        * _static_
            * [.zeros](#Vector3.zeros) ⇒ [<code>Vector3</code>](#Vector3)
            * [.ones](#Vector3.ones) ⇒ [<code>Vector3</code>](#Vector3)
            * [.ex](#Vector3.ex) ⇒ [<code>Vector3</code>](#Vector3)
            * [.ey](#Vector3.ey) ⇒ [<code>Vector3</code>](#Vector3)
            * [.ez](#Vector3.ez) ⇒ [<code>Vector3</code>](#Vector3)
            * [.scal(s)](#Vector3.scal) ⇒ [<code>Vector3</code>](#Vector3)
            * [.e(k)](#Vector3.e) ⇒ [<code>Vector3</code>](#Vector3)
            * [.sum(vectors)](#Vector3.sum) ⇒ [<code>Vector3</code>](#Vector3)
            * [.comb(scalars, vectors)](#Vector3.comb) ⇒ [<code>Vector3</code>](#Vector3)
            * [.fromArray(arr)](#Vector3.fromArray) ⇒ [<code>Vector3</code>](#Vector3)
            * [.der(vectors, steps)](#Vector3.der) ⇒ <code>Array</code>
    
    <a name="new_Vector3_new"></a>
    
    ### new Vector3(x, y, z)
    
    | Param | Type | Default | Description |
    | --- | --- | --- | --- |
    | x | <code>number</code> | <code>0</code> | x coordinate |
    | y | <code>number</code> | <code>0</code> | y coordinate |
    | z | <code>number</code> | <code>0</code> | z coordinate |
    
    <a name="Vector3+opp"></a>
    
    ### vector3.opp ⇒ [<code>Vector3</code>](#Vector3)
    **Kind**: instance property of [<code>Vector3</code>](#Vector3)  
    **Returns**: [<code>Vector3</code>](#Vector3) - reference to this  
    **Brief**: Opposite of the vector  
    <a name="Vector3+setRThetaPhi"></a>
    
    ### vector3.setRThetaPhi()
    **Kind**: instance method of [<code>Vector3</code>](#Vector3)  
    **Brief**: sets spherical coordinates  
    **Details**: Transforms spherical coordinates to cartesian coordinates  
    <a name="Vector3+fill"></a>
    
    ### vector3.fill(s)
    **Kind**: instance method of [<code>Vector3</code>](#Vector3)  
    **Brief**: fills the vector with a single value  
    
    | Param | Type | Description |
    | --- | --- | --- |
    | s | <code>number</code> | value used to fill |
    
    <a name="Vector3+add"></a>
    
    ### vector3.add(u) ⇒ [<code>Vector3</code>](#Vector3)
    **Kind**: instance method of [<code>Vector3</code>](#Vector3)  
    **Returns**: [<code>Vector3</code>](#Vector3) - reference to this  
    **Brief**: Addition between two vectors  
    
    | Param | Type | Description |
    | --- | --- | --- |
    | u | [<code>Vector3</code>](#Vector3) | vector to add |
    
    <a name="Vector3+sub"></a>
    
    ### vector3.sub(u) ⇒ [<code>Vector3</code>](#Vector3)
    **Kind**: instance method of [<code>Vector3</code>](#Vector3)  
    **Returns**: [<code>Vector3</code>](#Vector3) - reference to this  
    **Brief**: Subtraction between two vectors  
    
    | Param | Type | Description |
    | --- | --- | --- |
    | u | [<code>Vector3</code>](#Vector3) | vector to subtract |
    
    <a name="Vector3+mul"></a>
    
    ### vector3.mul(s) ⇒ [<code>Vector3</code>](#Vector3)
    **Kind**: instance method of [<code>Vector3</code>](#Vector3)  
    **Returns**: [<code>Vector3</code>](#Vector3) - reference to this  
    **Brief**: Scalar multiplication of the vector  
    
    | Param | Type | Description |
    | --- | --- | --- |
    | s | <code>number</code> | scalar to multiply |
    
    <a name="Vector3+div"></a>
    
    ### vector3.div(s) ⇒ [<code>Vector3</code>](#Vector3)
    **Kind**: instance method of [<code>Vector3</code>](#Vector3)  
    **Returns**: [<code>Vector3</code>](#Vector3) - reference to this  
    **Brief**: Scalar division of the vector  
    
    | Param | Type | Description |
    | --- | --- | --- |
    | s | <code>number</code> | scalar to divide |
    
    <a name="Vector3+scal"></a>
    
    ### vector3.scal(u) ⇒ <code>number</code>
    **Kind**: instance method of [<code>Vector3</code>](#Vector3)  
    **Returns**: <code>number</code> - value of scalar multiplication  
    **Brief**: Scalar product of two vector  
    
    | Param | Type | Description |
    | --- | --- | --- |
    | u | [<code>Vector3</code>](#Vector3) | Vector to multiply |
    
    <a name="Vector3+cross"></a>
    
    ### vector3.cross(u) ⇒ [<code>Vector3</code>](#Vector3)
    **Kind**: instance method of [<code>Vector3</code>](#Vector3)  
    **Returns**: [<code>Vector3</code>](#Vector3) - value of cross product  
    **Brief**: Cross product of two vector  
    
    | Param | Type | Description |
    | --- | --- | --- |
    | u | [<code>Vector3</code>](#Vector3) | Vector to multiply |
    
    <a name="Vector3+dist"></a>
    
    ### vector3.dist(u) ⇒ <code>number</code>
    **Kind**: instance method of [<code>Vector3</code>](#Vector3)  
    **Returns**: <code>number</code> - value of the distance  
    **Brief**: Distance between two vector  
    
    | Param | Type | Description |
    | --- | --- | --- |
    | u | [<code>Vector3</code>](#Vector3) | Other vector |
    
    <a name="Vector3+angle"></a>
    
    ### vector3.angle(u) ⇒ <code>number</code>
    **Kind**: instance method of [<code>Vector3</code>](#Vector3)  
    **Returns**: <code>number</code> - value of the angle in radians  
    **Brief**: Angle between two vector  
    
    | Param | Type | Description |
    | --- | --- | --- |
    | u | [<code>Vector3</code>](#Vector3) | Other vector |
    
    <a name="Vector3+cos"></a>
    
    ### vector3.cos(u) ⇒ <code>number</code>
    **Kind**: instance method of [<code>Vector3</code>](#Vector3)  
    **Returns**: <code>number</code> - value of the cosine  
    **Brief**: Cosine of the angle between two vector  
    
    | Param | Type | Description |
    | --- | --- | --- |
    | u | [<code>Vector3</code>](#Vector3) | Other vector |
    
    <a name="Vector3+sin"></a>
    
    ### vector3.sin(u) ⇒ <code>number</code>
    **Kind**: instance method of [<code>Vector3</code>](#Vector3)  
    **Returns**: <code>number</code> - value of the sine  
    **Brief**: Sine of the angle between two vector  
    
    | Param | Type | Description |
    | --- | --- | --- |
    | u | [<code>Vector3</code>](#Vector3) | Other vector |
    
    <a name="Vector3+tan"></a>
    
    ### vector3.tan(u) ⇒ <code>number</code>
    **Kind**: instance method of [<code>Vector3</code>](#Vector3)  
    **Returns**: <code>number</code> - value of the tangent  
    **Brief**: Tangent of the angle between two vector  
    
    | Param | Type | Description |
    | --- | --- | --- |
    | u | [<code>Vector3</code>](#Vector3) | Other vector |
    
    <a name="Vector3.zeros"></a>
    
    ### Vector3.zeros ⇒ [<code>Vector3</code>](#Vector3)
    **Kind**: static property of [<code>Vector3</code>](#Vector3)  
    **Returns**: [<code>Vector3</code>](#Vector3) - vector filled with 0  
    <a name="Vector3.ones"></a>
    
    ### Vector3.ones ⇒ [<code>Vector3</code>](#Vector3)
    **Kind**: static property of [<code>Vector3</code>](#Vector3)  
    **Returns**: [<code>Vector3</code>](#Vector3) - vector filled with 1  
    <a name="Vector3.ex"></a>
    
    ### Vector3.ex ⇒ [<code>Vector3</code>](#Vector3)
    **Kind**: static property of [<code>Vector3</code>](#Vector3)  
    **Returns**: [<code>Vector3</code>](#Vector3) - (1 0 0)  
    <a name="Vector3.ey"></a>
    
    ### Vector3.ey ⇒ [<code>Vector3</code>](#Vector3)
    **Kind**: static property of [<code>Vector3</code>](#Vector3)  
    **Returns**: [<code>Vector3</code>](#Vector3) - (0 1 0)  
    <a name="Vector3.ez"></a>
    
    ### Vector3.ez ⇒ [<code>Vector3</code>](#Vector3)
    **Kind**: static property of [<code>Vector3</code>](#Vector3)  
    **Returns**: [<code>Vector3</code>](#Vector3) - (0 0 1)  
    <a name="Vector3.scal"></a>
    
    ### Vector3.scal(s) ⇒ [<code>Vector3</code>](#Vector3)
    **Kind**: static method of [<code>Vector3</code>](#Vector3)  
    **Returns**: [<code>Vector3</code>](#Vector3) - vector filled with s  
    **Brief**: Scalar vector  
    
    | Param | Type | Description |
    | --- | --- | --- |
    | s | <code>number</code> | scalar value |
    
    <a name="Vector3.e"></a>
    
    ### Vector3.e(k) ⇒ [<code>Vector3</code>](#Vector3)
    **Kind**: static method of [<code>Vector3</code>](#Vector3)  
    **Brief**: Canonical basis  
    **Details**: The basis is ordered as e0 = ex, e1 = ey, e2 = ez  
    
    | Param |
    | --- |
    | k | 
    
    <a name="Vector3.sum"></a>
    
    ### Vector3.sum(vectors) ⇒ [<code>Vector3</code>](#Vector3)
    **Kind**: static method of [<code>Vector3</code>](#Vector3)  
    **Returns**: [<code>Vector3</code>](#Vector3) - value of the sum  
    **Brief**: Sums vectors in array  
    
    | Param | Type | Description |
    | --- | --- | --- |
    | vectors | <code>Array</code> | array of Vector3 |
    
    <a name="Vector3.comb"></a>
    
    ### Vector3.comb(scalars, vectors) ⇒ [<code>Vector3</code>](#Vector3)
    **Kind**: static method of [<code>Vector3</code>](#Vector3)  
    **Returns**: [<code>Vector3</code>](#Vector3) - value of linear combination  
    **Brief**: Linear combination of vectors in array with scalars  
    
    | Param | Type | Description |
    | --- | --- | --- |
    | scalars | <code>Array</code> | array of numbers |
    | vectors | <code>Array</code> | array of Vector3 |
    
    <a name="Vector3.fromArray"></a>
    
    ### Vector3.fromArray(arr) ⇒ [<code>Vector3</code>](#Vector3)
    **Kind**: static method of [<code>Vector3</code>](#Vector3)  
    **Returns**: [<code>Vector3</code>](#Vector3) - newly created vector  
    **Brief**: Create a vector with given array  
    
    | Param | Type | Description |
    | --- | --- | --- |
    | arr | <code>Array</code> | array containing cartesian coordinates |
    
    <a name="Vector3.der"></a>
    
    ### Vector3.der(vectors, steps) ⇒ <code>Array</code>
    **Kind**: static method of [<code>Vector3</code>](#Vector3)  
    **Returns**: <code>Array</code> - array representing the value of the derivative  
    **Brief**: Derivative of an array of vector with given steps  
    **Details**: Representing derivative of the array of Vector3 depending on a variable s
             such that s0 = 0, smax = sum of the steps
             If the original array is of size N, than the derivative is of size N - 1  
    
    | Param | Type | Description |
    | --- | --- | --- |
    | vectors | <code>Array</code> | array of Vector3 to process |
    | steps | <code>Array</code> | array of numbers representing steps between Vector3 |
    
    <a name="Vector3"></a>
    
    ## Vector3
    **Kind**: global class  
    **Brief**: Construct a Vector3 using cartesian coordinates  
    
    * [Vector3](#Vector3)
        * [new Vector3(x, y, z)](#new_Vector3_new)
        * _instance_
            * [.opp](#Vector3+opp) ⇒ [<code>Vector3</code>](#Vector3)
            * [.setRThetaPhi()](#Vector3+setRThetaPhi)
            * [.fill(s)](#Vector3+fill)
            * [.add(u)](#Vector3+add) ⇒ [<code>Vector3</code>](#Vector3)
            * [.sub(u)](#Vector3+sub) ⇒ [<code>Vector3</code>](#Vector3)
            * [.mul(s)](#Vector3+mul) ⇒ [<code>Vector3</code>](#Vector3)
            * [.div(s)](#Vector3+div) ⇒ [<code>Vector3</code>](#Vector3)
            * [.scal(u)](#Vector3+scal) ⇒ <code>number</code>
            * [.cross(u)](#Vector3+cross) ⇒ [<code>Vector3</code>](#Vector3)
            * [.dist(u)](#Vector3+dist) ⇒ <code>number</code>
            * [.angle(u)](#Vector3+angle) ⇒ <code>number</code>
            * [.cos(u)](#Vector3+cos) ⇒ <code>number</code>
            * [.sin(u)](#Vector3+sin) ⇒ <code>number</code>
            * [.tan(u)](#Vector3+tan) ⇒ <code>number</code>
        * _static_
            * [.zeros](#Vector3.zeros) ⇒ [<code>Vector3</code>](#Vector3)
            * [.ones](#Vector3.ones) ⇒ [<code>Vector3</code>](#Vector3)
            * [.ex](#Vector3.ex) ⇒ [<code>Vector3</code>](#Vector3)
            * [.ey](#Vector3.ey) ⇒ [<code>Vector3</code>](#Vector3)
            * [.ez](#Vector3.ez) ⇒ [<code>Vector3</code>](#Vector3)
            * [.scal(s)](#Vector3.scal) ⇒ [<code>Vector3</code>](#Vector3)
            * [.e(k)](#Vector3.e) ⇒ [<code>Vector3</code>](#Vector3)
            * [.sum(vectors)](#Vector3.sum) ⇒ [<code>Vector3</code>](#Vector3)
            * [.comb(scalars, vectors)](#Vector3.comb) ⇒ [<code>Vector3</code>](#Vector3)
            * [.fromArray(arr)](#Vector3.fromArray) ⇒ [<code>Vector3</code>](#Vector3)
            * [.der(vectors, steps)](#Vector3.der) ⇒ <code>Array</code>
    
    <a name="new_Vector3_new"></a>
    
    ### new Vector3(x, y, z)
    
    | Param | Type | Default | Description |
    | --- | --- | --- | --- |
    | x | <code>number</code> | <code>0</code> | x coordinate |
    | y | <code>number</code> | <code>0</code> | y coordinate |
    | z | <code>number</code> | <code>0</code> | z coordinate |
    
    <a name="Vector3+opp"></a>
    
    ### vector3.opp ⇒ [<code>Vector3</code>](#Vector3)
    **Kind**: instance property of [<code>Vector3</code>](#Vector3)  
    **Returns**: [<code>Vector3</code>](#Vector3) - reference to this  
    **Brief**: Opposite of the vector  
    <a name="Vector3+setRThetaPhi"></a>
    
    ### vector3.setRThetaPhi()
    **Kind**: instance method of [<code>Vector3</code>](#Vector3)  
    **Brief**: sets spherical coordinates  
    **Details**: Transforms spherical coordinates to cartesian coordinates  
    <a name="Vector3+fill"></a>
    
    ### vector3.fill(s)
    **Kind**: instance method of [<code>Vector3</code>](#Vector3)  
    **Brief**: fills the vector with a single value  
    
    | Param | Type | Description |
    | --- | --- | --- |
    | s | <code>number</code> | value used to fill |
    
    <a name="Vector3+add"></a>
    
    ### vector3.add(u) ⇒ [<code>Vector3</code>](#Vector3)
    **Kind**: instance method of [<code>Vector3</code>](#Vector3)  
    **Returns**: [<code>Vector3</code>](#Vector3) - reference to this  
    **Brief**: Addition between two vectors  
    
    | Param | Type | Description |
    | --- | --- | --- |
    | u | [<code>Vector3</code>](#Vector3) | vector to add |
    
    <a name="Vector3+sub"></a>
    
    ### vector3.sub(u) ⇒ [<code>Vector3</code>](#Vector3)
    **Kind**: instance method of [<code>Vector3</code>](#Vector3)  
    **Returns**: [<code>Vector3</code>](#Vector3) - reference to this  
    **Brief**: Subtraction between two vectors  
    
    | Param | Type | Description |
    | --- | --- | --- |
    | u | [<code>Vector3</code>](#Vector3) | vector to subtract |
    
    <a name="Vector3+mul"></a>
    
    ### vector3.mul(s) ⇒ [<code>Vector3</code>](#Vector3)
    **Kind**: instance method of [<code>Vector3</code>](#Vector3)  
    **Returns**: [<code>Vector3</code>](#Vector3) - reference to this  
    **Brief**: Scalar multiplication of the vector  
    
    | Param | Type | Description |
    | --- | --- | --- |
    | s | <code>number</code> | scalar to multiply |
    
    <a name="Vector3+div"></a>
    
    ### vector3.div(s) ⇒ [<code>Vector3</code>](#Vector3)
    **Kind**: instance method of [<code>Vector3</code>](#Vector3)  
    **Returns**: [<code>Vector3</code>](#Vector3) - reference to this  
    **Brief**: Scalar division of the vector  
    
    | Param | Type | Description |
    | --- | --- | --- |
    | s | <code>number</code> | scalar to divide |
    
    <a name="Vector3+scal"></a>
    
    ### vector3.scal(u) ⇒ <code>number</code>
    **Kind**: instance method of [<code>Vector3</code>](#Vector3)  
    **Returns**: <code>number</code> - value of scalar multiplication  
    **Brief**: Scalar product of two vector  
    
    | Param | Type | Description |
    | --- | --- | --- |
    | u | [<code>Vector3</code>](#Vector3) | Vector to multiply |
    
    <a name="Vector3+cross"></a>
    
    ### vector3.cross(u) ⇒ [<code>Vector3</code>](#Vector3)
    **Kind**: instance method of [<code>Vector3</code>](#Vector3)  
    **Returns**: [<code>Vector3</code>](#Vector3) - value of cross product  
    **Brief**: Cross product of two vector  
    
    | Param | Type | Description |
    | --- | --- | --- |
    | u | [<code>Vector3</code>](#Vector3) | Vector to multiply |
    
    <a name="Vector3+dist"></a>
    
    ### vector3.dist(u) ⇒ <code>number</code>
    **Kind**: instance method of [<code>Vector3</code>](#Vector3)  
    **Returns**: <code>number</code> - value of the distance  
    **Brief**: Distance between two vector  
    
    | Param | Type | Description |
    | --- | --- | --- |
    | u | [<code>Vector3</code>](#Vector3) | Other vector |
    
    <a name="Vector3+angle"></a>
    
    ### vector3.angle(u) ⇒ <code>number</code>
    **Kind**: instance method of [<code>Vector3</code>](#Vector3)  
    **Returns**: <code>number</code> - value of the angle in radians  
    **Brief**: Angle between two vector  
    
    | Param | Type | Description |
    | --- | --- | --- |
    | u | [<code>Vector3</code>](#Vector3) | Other vector |
    
    <a name="Vector3+cos"></a>
    
    ### vector3.cos(u) ⇒ <code>number</code>
    **Kind**: instance method of [<code>Vector3</code>](#Vector3)  
    **Returns**: <code>number</code> - value of the cosine  
    **Brief**: Cosine of the angle between two vector  
    
    | Param | Type | Description |
    | --- | --- | --- |
    | u | [<code>Vector3</code>](#Vector3) | Other vector |
    
    <a name="Vector3+sin"></a>
    
    ### vector3.sin(u) ⇒ <code>number</code>
    **Kind**: instance method of [<code>Vector3</code>](#Vector3)  
    **Returns**: <code>number</code> - value of the sine  
    **Brief**: Sine of the angle between two vector  
    
    | Param | Type | Description |
    | --- | --- | --- |
    | u | [<code>Vector3</code>](#Vector3) | Other vector |
    
    <a name="Vector3+tan"></a>
    
    ### vector3.tan(u) ⇒ <code>number</code>
    **Kind**: instance method of [<code>Vector3</code>](#Vector3)  
    **Returns**: <code>number</code> - value of the tangent  
    **Brief**: Tangent of the angle between two vector  
    
    | Param | Type | Description |
    | --- | --- | --- |
    | u | [<code>Vector3</code>](#Vector3) | Other vector |
    
    <a name="Vector3.zeros"></a>
    
    ### Vector3.zeros ⇒ [<code>Vector3</code>](#Vector3)
    **Kind**: static property of [<code>Vector3</code>](#Vector3)  
    **Returns**: [<code>Vector3</code>](#Vector3) - vector filled with 0  
    <a name="Vector3.ones"></a>
    
    ### Vector3.ones ⇒ [<code>Vector3</code>](#Vector3)
    **Kind**: static property of [<code>Vector3</code>](#Vector3)  
    **Returns**: [<code>Vector3</code>](#Vector3) - vector filled with 1  
    <a name="Vector3.ex"></a>
    
    ### Vector3.ex ⇒ [<code>Vector3</code>](#Vector3)
    **Kind**: static property of [<code>Vector3</code>](#Vector3)  
    **Returns**: [<code>Vector3</code>](#Vector3) - (1 0 0)  
    <a name="Vector3.ey"></a>
    
    ### Vector3.ey ⇒ [<code>Vector3</code>](#Vector3)
    **Kind**: static property of [<code>Vector3</code>](#Vector3)  
    **Returns**: [<code>Vector3</code>](#Vector3) - (0 1 0)  
    <a name="Vector3.ez"></a>
    
    ### Vector3.ez ⇒ [<code>Vector3</code>](#Vector3)
    **Kind**: static property of [<code>Vector3</code>](#Vector3)  
    **Returns**: [<code>Vector3</code>](#Vector3) - (0 0 1)  
    <a name="Vector3.scal"></a>
    
    ### Vector3.scal(s) ⇒ [<code>Vector3</code>](#Vector3)
    **Kind**: static method of [<code>Vector3</code>](#Vector3)  
    **Returns**: [<code>Vector3</code>](#Vector3) - vector filled with s  
    **Brief**: Scalar vector  
    
    | Param | Type | Description |
    | --- | --- | --- |
    | s | <code>number</code> | scalar value |
    
    <a name="Vector3.e"></a>
    
    ### Vector3.e(k) ⇒ [<code>Vector3</code>](#Vector3)
    **Kind**: static method of [<code>Vector3</code>](#Vector3)  
    **Brief**: Canonical basis  
    **Details**: The basis is ordered as e0 = ex, e1 = ey, e2 = ez  
    
    | Param |
    | --- |
    | k | 
    
    <a name="Vector3.sum"></a>
    
    ### Vector3.sum(vectors) ⇒ [<code>Vector3</code>](#Vector3)
    **Kind**: static method of [<code>Vector3</code>](#Vector3)  
    **Returns**: [<code>Vector3</code>](#Vector3) - value of the sum  
    **Brief**: Sums vectors in array  
    
    | Param | Type | Description |
    | --- | --- | --- |
    | vectors | <code>Array</code> | array of Vector3 |
    
    <a name="Vector3.comb"></a>
    
    ### Vector3.comb(scalars, vectors) ⇒ [<code>Vector3</code>](#Vector3)
    **Kind**: static method of [<code>Vector3</code>](#Vector3)  
    **Returns**: [<code>Vector3</code>](#Vector3) - value of linear combination  
    **Brief**: Linear combination of vectors in array with scalars  
    
    | Param | Type | Description |
    | --- | --- | --- |
    | scalars | <code>Array</code> | array of numbers |
    | vectors | <code>Array</code> | array of Vector3 |
    
    <a name="Vector3.fromArray"></a>
    
    ### Vector3.fromArray(arr) ⇒ [<code>Vector3</code>](#Vector3)
    **Kind**: static method of [<code>Vector3</code>](#Vector3)  
    **Returns**: [<code>Vector3</code>](#Vector3) - newly created vector  
    **Brief**: Create a vector with given array  
    
    | Param | Type | Description |
    | --- | --- | --- |
    | arr | <code>Array</code> | array containing cartesian coordinates |
    
    <a name="Vector3.der"></a>
    
    ### Vector3.der(vectors, steps) ⇒ <code>Array</code>
    **Kind**: static method of [<code>Vector3</code>](#Vector3)  
    **Returns**: <code>Array</code> - array representing the value of the derivative  
    **Brief**: Derivative of an array of vector with given steps  
    **Details**: Representing derivative of the array of Vector3 depending on a variable s
             such that s0 = 0, smax = sum of the steps
             If the original array is of size N, than the derivative is of size N - 1  
    
    | Param | Type | Description |
    | --- | --- | --- |
    | vectors | <code>Array</code> | array of Vector3 to process |
    | steps | <code>Array</code> | array of numbers representing steps between Vector3 |
    
