## Classes

<dl>
<dt><a href="#Solver">Solver</a></dt>
<dd></dd>
<dt><a href="#Solver">Solver</a></dt>
<dd></dd>
</dl>

<a name="Solver"></a>

## Solver
**Kind**: global class  
**Date**: 09/05/2019  
**Brief**: Solve second order differential equation  
**Details**: Solve equations with the form  d2u/dt2 = f(u, t) where :
- u is the unknown vector function also know as state vector
- d2u / dt2 denotes the second order derivative of u
- f(u, t) is a smooth function depending only on coordinates of u and time t
- v = du/dt is the derivative of u

This solver is designed to be used in two ways :
1. Step by dt solving. Get the next value of u giving the current and previous values of u
2. Trajectory solving. Give the number of steps, u0 and v0 and get an array containing u at each dt

Only explicit Euler's method is available for the moment.

The solver stores the field function used as Javacript function and the time dt between each solving dt
as a real number  
**Author**: samiBendou sbdh75@gmail.com  

* [Solver](#Solver)
    * [new Solver(field, dt)](#new_Solver_new)
    * [.step(cur, prev, t)](#Solver+step) ⇒ <code>Vector3</code>
    * [.initialTransform(u0, v0)](#Solver+initialTransform) ⇒ <code>Vector3</code>
    * [.solve(u0, v0, count)](#Solver+solve) ⇒ <code>Array</code>
    * [.trajectory(u0, v0, count, origin)](#Solver+trajectory) ⇒ <code>Trajectory</code> \| <code>BufferTrajectory</code>

<a name="new_Solver_new"></a>

### new Solver(field, dt)

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| field | <code>function</code> |  | Javascript function representing the output of the f() function. |
| dt | <code>number</code> | <code>1</code> | Constant time dt between two solving instant. |

<a name="Solver+step"></a>

### solver.step(cur, prev, t) ⇒ <code>Vector3</code>
**Kind**: instance method of [<code>Solver</code>](#Solver)  
**Returns**: <code>Vector3</code> - value of next state vector from ODE  
**Brief**: Get the next approximation value of ODE  
**Details**: Euler's explicit method is used to compute next state  

| Param | Type | Description |
| --- | --- | --- |
| cur | <code>Vector3</code> | current state vector |
| prev | <code>Vector3</code> | previous state vector |
| t | <code>number</code> | current duration |

<a name="Solver+initialTransform"></a>

### solver.initialTransform(u0, v0) ⇒ <code>Vector3</code>
**Kind**: instance method of [<code>Solver</code>](#Solver)  
**Returns**: <code>Vector3</code> - position right after initial instant  
**Brief**: Transform speed and position initial conditions  
**Details**: Transforms the u0, v0 initial condition into a u0, u1 initial condition
for the ODE. This mean that instead of giving initial speed and position,
you give initial position and position right after initial instant.  

| Param | Type | Description |
| --- | --- | --- |
| u0 | <code>Vector3</code> | initial position |
| v0 | <code>Vector3</code> | initial speed |

<a name="Solver+solve"></a>

### solver.solve(u0, v0, count) ⇒ <code>Array</code>
**Kind**: instance method of [<code>Solver</code>](#Solver)  
**Returns**: <code>Array</code> - array containing successive solutions of ODE as Vector3  
**Brief**: Solve ODE with speed and position initial condition  

| Param | Type | Description |
| --- | --- | --- |
| u0 | <code>Vector3</code> | initial position |
| v0 | <code>Vector3</code> | initial speed |
| count | <code>number</code> | number of steps to solve |

<a name="Solver+trajectory"></a>

### solver.trajectory(u0, v0, count, origin) ⇒ <code>Trajectory</code> \| <code>BufferTrajectory</code>
**Kind**: instance method of [<code>Solver</code>](#Solver)  
**Returns**: <code>Trajectory</code> \| <code>BufferTrajectory</code> - reference to `trajectory`  
**Brief**: Solve ODE and get trajectory  
**Details**: All the vectors will have the same origin  

| Param | Type | Description |
| --- | --- | --- |
| u0 | <code>Vector3</code> | initial position |
| v0 | <code>Vector3</code> | initial speed |
| count | <code>number</code> | number of steps to solve |
| origin | <code>Vector3</code> | origin to set for all point pairs |

<a name="Solver"></a>

## Solver
**Kind**: global class  
**Brief**: Construct a Solver with a given field and dt  

* [Solver](#Solver)
    * [new Solver(field, dt)](#new_Solver_new)
    * [.step(cur, prev, t)](#Solver+step) ⇒ <code>Vector3</code>
    * [.initialTransform(u0, v0)](#Solver+initialTransform) ⇒ <code>Vector3</code>
    * [.solve(u0, v0, count)](#Solver+solve) ⇒ <code>Array</code>
    * [.trajectory(u0, v0, count, origin)](#Solver+trajectory) ⇒ <code>Trajectory</code> \| <code>BufferTrajectory</code>

<a name="new_Solver_new"></a>

### new Solver(field, dt)

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| field | <code>function</code> |  | Javascript function representing the output of the f() function. |
| dt | <code>number</code> | <code>1</code> | Constant time dt between two solving instant. |

<a name="Solver+step"></a>

### solver.step(cur, prev, t) ⇒ <code>Vector3</code>
**Kind**: instance method of [<code>Solver</code>](#Solver)  
**Returns**: <code>Vector3</code> - value of next state vector from ODE  
**Brief**: Get the next approximation value of ODE  
**Details**: Euler's explicit method is used to compute next state  

| Param | Type | Description |
| --- | --- | --- |
| cur | <code>Vector3</code> | current state vector |
| prev | <code>Vector3</code> | previous state vector |
| t | <code>number</code> | current duration |

<a name="Solver+initialTransform"></a>

### solver.initialTransform(u0, v0) ⇒ <code>Vector3</code>
**Kind**: instance method of [<code>Solver</code>](#Solver)  
**Returns**: <code>Vector3</code> - position right after initial instant  
**Brief**: Transform speed and position initial conditions  
**Details**: Transforms the u0, v0 initial condition into a u0, u1 initial condition
for the ODE. This mean that instead of giving initial speed and position,
you give initial position and position right after initial instant.  

| Param | Type | Description |
| --- | --- | --- |
| u0 | <code>Vector3</code> | initial position |
| v0 | <code>Vector3</code> | initial speed |

<a name="Solver+solve"></a>

### solver.solve(u0, v0, count) ⇒ <code>Array</code>
**Kind**: instance method of [<code>Solver</code>](#Solver)  
**Returns**: <code>Array</code> - array containing successive solutions of ODE as Vector3  
**Brief**: Solve ODE with speed and position initial condition  

| Param | Type | Description |
| --- | --- | --- |
| u0 | <code>Vector3</code> | initial position |
| v0 | <code>Vector3</code> | initial speed |
| count | <code>number</code> | number of steps to solve |

<a name="Solver+trajectory"></a>

### solver.trajectory(u0, v0, count, origin) ⇒ <code>Trajectory</code> \| <code>BufferTrajectory</code>
**Kind**: instance method of [<code>Solver</code>](#Solver)  
**Returns**: <code>Trajectory</code> \| <code>BufferTrajectory</code> - reference to `trajectory`  
**Brief**: Solve ODE and get trajectory  
**Details**: All the vectors will have the same origin  

| Param | Type | Description |
| --- | --- | --- |
| u0 | <code>Vector3</code> | initial position |
| v0 | <code>Vector3</code> | initial speed |
| count | <code>number</code> | number of steps to solve |
| origin | <code>Vector3</code> | origin to set for all point pairs |

