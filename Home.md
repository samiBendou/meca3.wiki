# meca3 Wiki

Welcome to the meca3 wiki. Here is contained the full documentation of the module.

### Getting Started

#### Basic concepts

meca3 library is designed to :
- Represent a _vector_ and a _point_ in 3D space
- Represent the _trajectory_ of a point in 3D space
- Represent a _3x3 matrix_
- Perform _geometrical transformations_
- Solve ODE representing a point moving into a time dependant _field_

The module is divided in sub-modules. Each of theses contains a class with the same name of the sub-module. For example,
`Vector3.js` sub-module contains the `Vector3` class.

##### Structure of package

The package has an object oriented structure as follows :

<div style="width: 640px; height: 480px; margin: 10px; position: relative;"><iframe allowfullscreen frameborder="0" style="width:640px; height:480px" src="https://www.lucidchart.com/documents/embeddedchart/fc7489c5-a25e-426f-a0d8-7b27be15a3a5" id="I4rkZdr35ET~"></iframe></div>

![Class Diagram](https://github.com/samiBendou/meca3/blob/master/classdiagram.png?raw=true)

**Notes :** 
- This diagram represents **only the main features** of the package.
- Red relationships means that a strong reference is used.
- Properties suffixed by `()` are Javascript **method property**

Each class and method is documented within the code so you can precisely determine the
inputs and outputs of a function.

##### Object oriented syntax

The object oriented structure allows to perform operations chaining with manual copy management.
```js
    u = v.copy().add(w); // Creates a new Vector3 : u = v + w
    v.add(w); // Add w into v : v = v + w
```
**Note :**  The first line does not change v or w.

##### 3D space representation

The `Matrix3` and `Vector3` classes are using a cartesian coordinates syntax.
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
