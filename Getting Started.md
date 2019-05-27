# Getting Started

### Structure of package

The package has an object oriented structure as follows :

https://www.lucidchart.com/documents/view/fc7489c5-a25e-426f-a0d8-7b27be15a3a5

**Notes :** 
- This diagram represents **only the main features** of the package.
- Red relationships means that a strong reference is used.
- Properties suffixed by `()` are Javascript **method property**

Each class and method is documented within the code so you can precisely determine the
inputs and outputs of a function.

### Object oriented syntax

The object oriented structure allows to perform operations chaining with manual copy management.
```js
    u = v.copy().add(w); // Creates a new Vector3 : u = v + w
    v.add(w); // Add w into v : v = v + w
```
**Note :**  The first line does not change v or w.

### Function property

The framework uses a lot of properties that are not stored in memory
but can be get and set as regular properties. Take a look a the example bellow
```js
u = new Vector3.ex; // v = (1 0 0)
u.r = 2; // u = (2 0 0)
```

### 3D space representation

#### Vector space

The `Matrix3` and `Vector3` classes are using a cartesian coordinates syntax to represent 3 dimensional euclidean space.
```js
    let u = Vector3.ex; // u = (1, 0, 0)
    u.y = 2; // u = (1, 2, 0)
    
    let m = Matrix3.eye; // m = identity 3x3 matrix
    m.x.x = 2; // m00 = 2
    m.x.y = 2; // m01 = 2
    m.y.x = 2; // m10 = 2
```

The `Vector3` can be represented in commons different modes such as cylindrical and spherical.
```js
let u = Vector3.ones;
console.log(u.r); // outputs +sqrt(3), the norm of u
console.log(u.theta); // outputs +pi/4, the angle between u and ex
console.log(u.phi); // outputs +pi/4, the angle between u and ez
```

Operations can be performed between `Matrix3` and `Vector3`.
```js
let m = Matrix3.ones; // m = matrix filled with ones
let u = Vector3.ey; // u = (0, 1, 0)
console.log(m.map(u).toString()) // outputs (1, 1, 1)
```

#### Affine space

The `PointPair` object allows to represent affine space objects.
