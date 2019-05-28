Welcome to this quick starting guide. 

## Basic concepts

Here we present the ideas to have in mind when coding with meca3 module.

### Conventions

In all the code and documentation assume that :
- `u`, `v`, `w` will always name a `Vector3`
- `m` will always name a `Matrix3`
- `i` will always name a row index
- `j` will always name a column index
- `s` will always name a real number

### Object oriented syntax

The module has an object-oriented syntax. Each class provides instance methods to perform _mathematical operations_ and 
static methods as _generators_ of instances.

**Example**
```js
    let u = Vector3.ex; // Creates a new Vector3 : (1 0 0)
    console.log(u.toString()) // prints (1 0 0)
```

### Object specification

#### copy of instance
Each class provides a `.copy()` instance method that returns a `new` instance of the initial object.

#### equality
Each class provides a method named `.isEqual()` that compares two objects of the same class and return `true` when the two objects are equal in a mathematical meaning.

#### string interface
The method `.toString()` returns a short string representing the object. The output is more concise than the output when directly printing the object.

### Operations chaining

The object oriented structure allows to perform operations chaining

**Example**
```js
    let u = v.copy().add(w); // Creates a new Vector3 : u = v + w
    v.add(w); // Adds w into v : v = v + w
```
**Note :**  The first line does not change `v` or `w`.

Some methods perform operations between object an object of the same type as the calling object.
Theses methods store the result in `this` and return a reference to `this`. 
You have manage copy manually in order to avoid to modify your instances intentionally.

### Function property

The framework uses a lot of properties that are not stored in memory but that can be get and set as regular properties.

**Example**
```js
u = new Vector3.ex; // v = (1 0 0)
u.r = 2; // u = (2 0 0)
```

Theses properties are documented in as regular property. If nothing is specified, the property can be set and get.

## 3D space representation

### Vector space

The `Matrix3` and `Vector3` classes are using a cartesian coordinates syntax to represent 3 dimensional euclidean space.
```js
    let u = Vector3.ex; // u = (1 0 0)
    u.y = 2; // u = (1 2 0)
    
    let m = Matrix3.eye; // m = identity matrix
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
let u = Vector3.ey; // u = (0 1 0)
console.log(m.map(u).toString()) // outputs (1 1 1)
```

### Affine space

The `PointPair` object allows to represent affine space objects.
