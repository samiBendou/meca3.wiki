<a name="VSpace"></a>

## VSpace
**Kind**: global class  
**Brief**: operations in _vector space_  
**Details**: This static class represents operations provided on a vector and matrix array such as **addition** and
**linear combination**  
**Author**: samiBendou  

* [VSpace](#VSpace)
    * [.sum(vectors)](#VSpace.sum) ⇒ <code>Vector3</code> \| <code>Matrix3</code>
    * [.comb(scalars, vectors)](#VSpace.comb) ⇒ <code>Vector3</code> \| <code>Matrix3</code>

<a name="VSpace.sum"></a>

### VSpace.sum(vectors) ⇒ <code>Vector3</code> \| <code>Matrix3</code>
**Kind**: static method of [<code>VSpace</code>](#VSpace)  
**Returns**: <code>Vector3</code> \| <code>Matrix3</code> - value of the sum  
**Brief**: sums vectors in array  

| Param | Type | Description |
| --- | --- | --- |
| vectors | <code>Array</code> | array of `Vector3` or `Matrix3` |

<a name="VSpace.comb"></a>

### VSpace.comb(scalars, vectors) ⇒ <code>Vector3</code> \| <code>Matrix3</code>
**Kind**: static method of [<code>VSpace</code>](#VSpace)  
**Returns**: <code>Vector3</code> \| <code>Matrix3</code> - value of linear combination  
**Brief**: linear combination of vectors in array  

| Param | Type | Description |
| --- | --- | --- |
| scalars | <code>Array</code> | array of numbers |
| vectors | <code>Array</code> | array of `Vector3` or `Matrix3` |

