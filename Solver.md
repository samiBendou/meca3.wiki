<a name="Solver"></a>

## Solver
**Kind**: global class  
**Brief**: second order differential equations solver  
**Details**: `Solver` class allows to solve equations with the form  **d2u/dt2 = f(u, v, t)**.

We introduce the following definition :
- **u** is the _unknown vector_ function
- **v = du/dt0** is the _derivative_ of **u**
- **d2u/dt2** denotes the _second order derivative_ of **u**
- **f(u, t)** is a _smooth function_ depending only on coordinates of **u** and time **t**

Only explicit Euler's method is available for the moment.

Construct a solver by giving a solving step **dt0** as `number `and a function **f** as `function`.

#### Features

- **Step by step solving**. Get the next value of **u** giving the current and previous values of u

- **Global solving**. Give the number of steps, **u0** and **v0** and get an array of samples solutions  
**Author**: samiBendou  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| **f** | <code>function</code> | function as Javascript function that takes as parameter a `Vector3` and returns a `Vector3`. |
| dt1 | <code>number</code> | current step between solution samples |
| dt0 | <code>number</code> | previous step between solution samples |
| method | <code>Solver.methods</code> | current step between solution samples |


* [Solver](#Solver)
    * [.step(u1, u0, [t], [dt], [method])](#Solver+step) ⇒ <code>Vector3</code>
    * [.buffer(trajectory, [dt], [origin], [method])](#Solver+buffer) ⇒ <code>BufferTrajectory</code>
    * [.initialTransform(u0, v0, [dt0])](#Solver+initialTransform) ⇒ <code>Vector3</code>
    * [.solve(u0, v0, count, dt, [method])](#Solver+solve) ⇒ <code>Array</code>
    * [.solveMax(u0, v0, tmax, [dt], [method])](#Solver+solveMax) ⇒ <code>Array</code>
    * [.trajectory(u0, v0, count, dt, [origin], [method])](#Solver+trajectory) ⇒ <code>Trajectory</code>
    * [.trajectoryMax(u0, v0, tmax, [dt], [origin], [method])](#Solver+trajectoryMax) ⇒ <code>Trajectory</code>

<a name="Solver+step"></a>

### solver.step(u1, u0, [t], [dt], [method]) ⇒ <code>Vector3</code>
**Kind**: instance method of [<code>Solver</code>](#Solver)  
**Returns**: <code>Vector3</code> - value of next solution from ODE  
**Brief**: compute one solution step  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| u1 | <code>Vector3</code> |  | current value of unknown vector |
| u0 | <code>Vector3</code> |  | previous value of unknown vector |
| [t] | <code>number</code> | <code>0</code> | duration since initial instant |
| [dt] | <code>number</code> |  | time step for this iteration |
| [method] | <code>string</code> |  | method to use for this step |

<a name="Solver+buffer"></a>

### solver.buffer(trajectory, [dt], [origin], [method]) ⇒ <code>BufferTrajectory</code>
**Kind**: instance method of [<code>Solver</code>](#Solver)  
**Returns**: <code>BufferTrajectory</code> - reference to `trajectory`  
**Brief**: compute one solution step with given trajectory  
**Details**: Adds an iteration of solution to the trajectory as a `PointPair` object.
the position of the observer can be specified of the added `PointPair` but it will
not be taken in account in movement computation.
if no observer's position is specified then the last one in trajectory is taken.  

| Param | Type | Description |
| --- | --- | --- |
| trajectory | <code>BufferTrajectory</code> | buffer to store the computed iteration |
| [dt] | <code>number</code> | time step for this iteration |
| [origin] | <code>Vector3</code> | origin to set for the solution |
| [method] | <code>string</code> | method to use for this step |

<a name="Solver+initialTransform"></a>

### solver.initialTransform(u0, v0, [dt0]) ⇒ <code>Vector3</code>
**Kind**: instance method of [<code>Solver</code>](#Solver)  
**Returns**: <code>Vector3</code> - solution right after initial instant  
**Brief**: transform speed and position initial conditions  
**Details**: Transforms the **u0**, **v0** initial condition into a **u0**, **u1** initial condition.
`this.dt0` is modified after the operation.  

| Param | Type | Description |
| --- | --- | --- |
| u0 | <code>Vector3</code> | initial unknown |
| v0 | <code>Vector3</code> | initial derivative of unknown |
| [dt0] | <code>number</code> | initial time step |

<a name="Solver+solve"></a>

### solver.solve(u0, v0, count, dt, [method]) ⇒ <code>Array</code>
**Kind**: instance method of [<code>Solver</code>](#Solver)  
**Returns**: <code>Array</code> - array containing successive solutions of ODE as `Vector3`  
**Brief**: solve ODE with by giving number of iterations  
**Details**: `dt0` array must be of _size `count - 1`.  

| Param | Type | Description |
| --- | --- | --- |
| u0 | <code>Vector3</code> | initial unknown |
| v0 | <code>Vector3</code> | initial derivative of unknown |
| count | <code>number</code> | number of steps to solve |
| dt | <code>Array</code> \| <code>number</code> | time steps between each iteration |
| [method] | <code>string</code> | solving method to use |

<a name="Solver+solveMax"></a>

### solver.solveMax(u0, v0, tmax, [dt], [method]) ⇒ <code>Array</code>
**Kind**: instance method of [<code>Solver</code>](#Solver)  
**Returns**: <code>Array</code> - array containing successive solutions of ODE as `Vector3`  
**Brief**: solve ODE by giving duration  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| u0 | <code>Vector3</code> |  | initial unknown |
| v0 | <code>Vector3</code> |  | initial derivative of unknown |
| tmax | <code>number</code> |  | total solving duration |
| [dt] | <code>number</code> | <code>1</code> | constant time step iterations |
| [method] | <code>string</code> |  | solving method to use |

<a name="Solver+trajectory"></a>

### solver.trajectory(u0, v0, count, dt, [origin], [method]) ⇒ <code>Trajectory</code>
**Kind**: instance method of [<code>Solver</code>](#Solver)  
**Returns**: <code>Trajectory</code> - new instance of trajectory containing the solution  
**Brief**: solve ODE with by giving number of iterations  
**Details**: The observer is considered as immobile.  

| Param | Type | Description |
| --- | --- | --- |
| u0 | <code>Vector3</code> | initial position of mobile |
| v0 | <code>Vector3</code> | initial speed of mobile |
| count | <code>number</code> | number of steps to solve |
| dt | <code>Array</code> \| <code>number</code> | time steps between each iteration |
| [origin] | <code>Vector3</code> | observer's position |
| [method] | <code>string</code> | solving method to use |

<a name="Solver+trajectoryMax"></a>

### solver.trajectoryMax(u0, v0, tmax, [dt], [origin], [method]) ⇒ <code>Trajectory</code>
**Kind**: instance method of [<code>Solver</code>](#Solver)  
**Returns**: <code>Trajectory</code> - new instance of trajectory containing the solution  
**Brief**: solve ODE with by giving duration  
**Details**: The observer is considered as immobile.  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| u0 | <code>Vector3</code> |  | initial position of mobile |
| v0 | <code>Vector3</code> |  | initial speed of mobile |
| tmax | <code>number</code> |  | total solving duration |
| [dt] | <code>number</code> | <code>1</code> | constant time step iterations |
| [origin] | <code>Vector3</code> |  | observer's position |
| [method] | <code>string</code> |  | solving method to use |

