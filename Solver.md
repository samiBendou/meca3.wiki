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
1. Step by step solving. Get the next value of u giving the current and previous values of u
2. Trajectory solving. Give the number of steps, u0 and v0 and get an array containing u at each step

Only explicit Euler's method is available for the moment.

The solver stores the field function used as Javacript function and the time step between each solving step
as a real number  
**Author**: samiBendou sbdh75@gmail.com  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| field | <code>function</code> | Javascript function representing the output of the f(., .) function. |
| step | <code>Number</code> | Constant time step between two solving instant. |


* [Solver](#Solver)
    * [new Solver(field, step)](#new_Solver_new)
    * [.eulerStep(cur, prev, t)](#Solver+eulerStep) ⇒ <code>Vector3</code>
    * [.initialTransform(u0, v0)](#Solver+initialTransform) ⇒ <code>Vector3</code>
    * [.solve(u0, v0, count)](#Solver+solve) ⇒ <code>Array</code>

<a name="new_Solver_new"></a>

### new Solver(field, step)

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| field | <code>function</code> |  | Javascript function representing the output of the f(., .) function. |
| step | <code>Number</code> | <code>1</code> | Constant time step between two solving instant. |

<a name="Solver+eulerStep"></a>

### solver.eulerStep(cur, prev, t) ⇒ <code>Vector3</code>
**Kind**: instance method of [<code>Solver</code>](#Solver)  
**Returns**: <code>Vector3</code> - value of next state vector from ODE  
**Brief**: Get the next approximation value of ODE  
**Details**: Euler's explicit method is used to compute next state  

| Param | Type | Description |
| --- | --- | --- |
| cur | <code>Vector3</code> | current state vector |
| prev | <code>Vector3</code> | previous state vector |
| t | <code>Vector3</code> | current duration |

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
**Brief**: Solve a given number of steps of ODE  
**Details**:   

| Param | Type | Description |
| --- | --- | --- |
| u0 | <code>Vector3</code> | initial position |
| v0 | <code>Vector3</code> | initial speed |
| count | <code>number</code> |  |

<a name="Solver"></a>

## Solver
**Kind**: global class  
**Brief**: Construct a Solver with a given field and step  

* [Solver](#Solver)
    * [new Solver(field, step)](#new_Solver_new)
    * [.eulerStep(cur, prev, t)](#Solver+eulerStep) ⇒ <code>Vector3</code>
    * [.initialTransform(u0, v0)](#Solver+initialTransform) ⇒ <code>Vector3</code>
    * [.solve(u0, v0, count)](#Solver+solve) ⇒ <code>Array</code>

<a name="new_Solver_new"></a>

### new Solver(field, step)

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| field | <code>function</code> |  | Javascript function representing the output of the f(., .) function. |
| step | <code>Number</code> | <code>1</code> | Constant time step between two solving instant. |

<a name="Solver+eulerStep"></a>

### solver.eulerStep(cur, prev, t) ⇒ <code>Vector3</code>
**Kind**: instance method of [<code>Solver</code>](#Solver)  
**Returns**: <code>Vector3</code> - value of next state vector from ODE  
**Brief**: Get the next approximation value of ODE  
**Details**: Euler's explicit method is used to compute next state  

| Param | Type | Description |
| --- | --- | --- |
| cur | <code>Vector3</code> | current state vector |
| prev | <code>Vector3</code> | previous state vector |
| t | <code>Vector3</code> | current duration |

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
**Brief**: Solve a given number of steps of ODE  
**Details**:   

| Param | Type | Description |
| --- | --- | --- |
| u0 | <code>Vector3</code> | initial position |
| v0 | <code>Vector3</code> | initial speed |
| count | <code>number</code> |  |

