[umt](../wiki/globals) / compact

# Function: compact()

> **compact**\<`T`\>(`array`): `T`[]

Defined in: [Array/compact.ts:9](https://github.com/riya-amemiya/UMT/blob/0eac3d1b40a96b7894a5cf294645cfc734c8a2e8/package/main/src/Array/compact.ts#L9)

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
