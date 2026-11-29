[umt](../wiki/globals) / compact

# Function: compact()

> **compact**\<`T`\>(`array`): `T`[]

Defined in: [Array/compact.ts:9](https://github.com/riya-amemiya/UMT/blob/4a98ccdef4484c71c0a6b49789e55da42f6146e5/package/main/src/Array/compact.ts#L9)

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
