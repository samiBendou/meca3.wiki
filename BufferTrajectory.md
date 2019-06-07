<a name="BufferTrajectory"></a>

## BufferTrajectory
**Kind**: global class  
**Brief**: fixed _size trajectory  
**Details**: `BufferTrajectory` class inherit from `Trajectory` class.

Construct a `BufferTrajectory` by giving the _size_ of the buffer and a base `Trajectory` object.

#### Features

- **Fixed _size** array to represent trajectory

- **Insertion by replacement** when buffer is full

- Extends all the features from `Trajectory` class  
**Author**: samiBendou  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| size | <code>number</code> | number of elements to store in buffer |
| addIndex | <code>number</code> | index where to insert new values of position |


* [BufferTrajectory](#BufferTrajectory)
    * _instance_
        * [.bufferize(trajectory)](#BufferTrajectory+bufferize) ⇒ [<code>BufferTrajectory</code>](#BufferTrajectory)
        * [.add(pair, [dt])](#BufferTrajectory+add) ⇒ <code>Trajectory</code>
    * _static_
        * [.discrete(positions, dt, [origin])](#BufferTrajectory.discrete) ⇒ <code>Trajectory</code>

<a name="BufferTrajectory+bufferize"></a>

### bufferTrajectory.bufferize(trajectory) ⇒ [<code>BufferTrajectory</code>](#BufferTrajectory)
**Kind**: instance method of [<code>BufferTrajectory</code>](#BufferTrajectory)  
**Returns**: [<code>BufferTrajectory</code>](#BufferTrajectory) - reference to `this`  
**Brief**: initialize a buffer trajectory with a `Trajectory  
**Details**: This method behaves as follows :
- If buffer's _size is greater then trajectory _size, then the whole
trajectory is added at the beginning of the buffer and the rest is filled with zeros.

- If buffer's _size is smaller then trajectory _size, then the trajectory is
truncated and only the last elements of the trajectory are added.  

| Param | Type | Description |
| --- | --- | --- |
| trajectory | <code>Trajectory</code> | trajectory to bufferize |

<a name="BufferTrajectory+add"></a>

### bufferTrajectory.add(pair, [dt]) ⇒ <code>Trajectory</code>
**Kind**: instance method of [<code>BufferTrajectory</code>](#BufferTrajectory)  
**Returns**: <code>Trajectory</code> - reference to `this`  
**Brief**: add a new point pair to the trajectory  
**Details**: `addIndex` is incremented each time a point is added.

When `addIndex` is greater than the _size of the buffer, it is set to zero.

The value contained at `addIndex` is replaced when adding new points.  

| Param | Type | Description |
| --- | --- | --- |
| pair | <code>PointPair</code> | position point pair |
| [dt] | <code>number</code> | time step elapsed between last position |

<a name="BufferTrajectory.discrete"></a>

### BufferTrajectory.discrete(positions, dt, [origin]) ⇒ <code>Trajectory</code>
**Kind**: static method of [<code>BufferTrajectory</code>](#BufferTrajectory)  
**Returns**: <code>Trajectory</code> - new instance of trajectory  
**Brief**: trajectory from array of position vectors or point pairs  
**Details**: If `positions` is given as `Array` of `Vector3` then the observer is considered as immobile.
If `position` is given as `Array` of `PointPair`, then the observer is mobile and you don't have to specify
the parameter `origin`.  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| positions | <code>Array</code> |  | successive positions of the mobile |
| dt | <code>Array</code> \| <code>number</code> | <code>1</code> | time step between each position |
| [origin] | <code>Vector3</code> |  | observer's position |

