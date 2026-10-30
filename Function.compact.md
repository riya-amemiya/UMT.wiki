[umt](../wiki/globals) / compact

# Function: compact()

> **compact**\<`T`\>(`array`): `T`[]

Defined in: [Array/compact.ts:9](https://github.com/riya-amemiya/UMT/blob/f8dfe51541b18e339dfbb6838b1922a8ae5f4d3b/package/main/src/Array/compact.ts#L9)

Creates an array with all falsey values removed

## Type Parameters

### T

`T`

## Parameters

### array

`T`[]

The array to compact

## Returns

`T`[]

Returns the new array of filtered values

## Example

```ts
compact([0, 1, false, 2, '', 3]); // [1, 2, 3]
compact([null, undefined, NaN, 0, false, '']); // []
```
