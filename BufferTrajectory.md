## Classes

<dl>
<dt><a href="#BufferTrajectory">BufferTrajectory</a></dt>
<dd></dd>
<dt><a href="#BufferTrajectory">BufferTrajectory</a></dt>
<dd></dd>
</dl>

<a name="BufferTrajectory"></a>

## BufferTrajectory
**Kind**: global class  
**Date**: 09/05/2019  
**Brief**: Fixed size buffer for Trajectory class  
**Details**: This trajectory behaves the same as Trajectory class for the most expect that
it stores a fixed number of PointPairs in the pairs array.

When adding a new PointPair, if there is not enough space in the array the point is added at the beginning
of the array and old values are replaced progressively.  
**Author**: samiBendou sbdh75@gmail.com  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| addIndex | <code>Number</code> | Index where to put new values of position. Eg. If the buffer is of size 3 and only 2 elements have been added addIndex is equal 2. |


* [BufferTrajectory](#BufferTrajectory)
    * [new BufferTrajectory(size, trajectory)](#new_BufferTrajectory_new)
    * [.bufferize(trajectory)](#BufferTrajectory+bufferize) ⇒ [<code>BufferTrajectory</code>](#BufferTrajectory)
    * [.add(pair, step)](#BufferTrajectory+add) ⇒ <code>Trajectory</code>

<a name="new_BufferTrajectory_new"></a>

### new BufferTrajectory(size, trajectory)

| Param | Type | Description |
| --- | --- | --- |
| size | <code>Number</code> | size Number of samples in the buffer |
| trajectory | <code>Trajectory</code> | trajectory to bufferize |

<a name="BufferTrajectory+bufferize"></a>

### bufferTrajectory.bufferize(trajectory) ⇒ [<code>BufferTrajectory</code>](#BufferTrajectory)
**Kind**: instance method of [<code>BufferTrajectory</code>](#BufferTrajectory)  
**Returns**: [<code>BufferTrajectory</code>](#BufferTrajectory) - reference to this  
**Brief**: Initialize a buffer trajectory with a trajectory  
**Details**: The behavior is the following :
- If buffer's size is greater then trajectory size, than the whole
trajectory is added at the beginning of the buffer and the rest is filled with zeros.

- If buffer's size is smaller then trajectory size, than the trajectory is
truncated and only the last elements of the trajectory are added.  

| Param | Type | Description |
| --- | --- | --- |
| trajectory | <code>Trajectory</code> | trajectory to bufferize |

<a name="BufferTrajectory+add"></a>

### bufferTrajectory.add(pair, step) ⇒ <code>Trajectory</code>
**Kind**: instance method of [<code>BufferTrajectory</code>](#BufferTrajectory)  
**Returns**: <code>Trajectory</code> - reference to this  
**Brief**: Add a new point pair to the trajectory  
**Details**: The point pair moves the add index such that when it's greater than the size of the buffer,
it is set to zero. addIndex is incremented each time this function is called.  

| Param | Type | Description |
| --- | --- | --- |
| pair | <code>PointPair</code> | position point pair |
| step | <code>number</code> \| <code>undefined</code> | time step elapsed between last position |

<a name="BufferTrajectory"></a>

## BufferTrajectory
**Kind**: global class  
**Brief**: Construct buffer trajectory using buffer trajectory  
**Details**: bufferize method is used  

* [BufferTrajectory](#BufferTrajectory)
    * [new BufferTrajectory(size, trajectory)](#new_BufferTrajectory_new)
    * [.bufferize(trajectory)](#BufferTrajectory+bufferize) ⇒ [<code>BufferTrajectory</code>](#BufferTrajectory)
    * [.add(pair, step)](#BufferTrajectory+add) ⇒ <code>Trajectory</code>

<a name="new_BufferTrajectory_new"></a>

### new BufferTrajectory(size, trajectory)

| Param | Type | Description |
| --- | --- | --- |
| size | <code>Number</code> | size Number of samples in the buffer |
| trajectory | <code>Trajectory</code> | trajectory to bufferize |

<a name="BufferTrajectory+bufferize"></a>

### bufferTrajectory.bufferize(trajectory) ⇒ [<code>BufferTrajectory</code>](#BufferTrajectory)
**Kind**: instance method of [<code>BufferTrajectory</code>](#BufferTrajectory)  
**Returns**: [<code>BufferTrajectory</code>](#BufferTrajectory) - reference to this  
**Brief**: Initialize a buffer trajectory with a trajectory  
**Details**: The behavior is the following :
- If buffer's size is greater then trajectory size, than the whole
trajectory is added at the beginning of the buffer and the rest is filled with zeros.

- If buffer's size is smaller then trajectory size, than the trajectory is
truncated and only the last elements of the trajectory are added.  

| Param | Type | Description |
| --- | --- | --- |
| trajectory | <code>Trajectory</code> | trajectory to bufferize |

<a name="BufferTrajectory+add"></a>

### bufferTrajectory.add(pair, step) ⇒ <code>Trajectory</code>
**Kind**: instance method of [<code>BufferTrajectory</code>](#BufferTrajectory)  
**Returns**: <code>Trajectory</code> - reference to this  
**Brief**: Add a new point pair to the trajectory  
**Details**: The point pair moves the add index such that when it's greater than the size of the buffer,
it is set to zero. addIndex is incremented each time this function is called.  

| Param | Type | Description |
| --- | --- | --- |
| pair | <code>PointPair</code> | position point pair |
| step | <code>number</code> \| <code>undefined</code> | time step elapsed between last position |

