[umt](../wiki/globals) / compact

# Function: compact()

> **compact**\<`T`\>(`array`): `T`[]

Defined in: [Array/compact.ts:9](https://github.com/riya-amemiya/UMT/blob/73d4d578dd105d373c8d81a4f97bad8012cad158/package/main/src/Array/compact.ts#L9)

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
