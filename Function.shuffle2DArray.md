[umt](../wiki/globals) / shuffle2DArray

# Function: shuffle2DArray()

> **shuffle2DArray**\<`T`\>(`array`): `T`[][]

Defined in: [Array/shuffle2DArray.ts:9](https://github.com/riya-amemiya/UMT/blob/91f9a550dc40cf5658548d118bce2a6c4e22857d/package/main/src/Array/shuffle2DArray.ts#L9)

Shuffles all elements in a 2D array while maintaining the row lengths

## Type Parameters

### T

`T`

## Parameters

### array

`T`[][]

The 2D array to shuffle

## Returns

`T`[][]

A new 2D array with shuffled elements

## Example

```ts
shuffle2DArray([[1, 2], [3, 4], [5, 6]]);
// Result: [[1, 3], [6, 4], [2, 5]]
```
