[umt](../wiki/globals) / zip

# Function: zip()

> **zip**\<`T`\>(...`arrays`): [`ZipArrayType`](../wiki/TypeAlias.ZipArrayType)\<`T`\>

Defined in: [Array/zip.ts:11](https://github.com/riya-amemiya/UMT/blob/17098e0ec7a062b060135007e50ff5f21898f100/package/main/src/Array/zip.ts#L11)

Creates a new array by combining elements from multiple arrays at corresponding positions

## Type Parameters

### T

`T` *extends* `unknown`[][]

## Parameters

### arrays

...`T`

List of arrays to combine

## Returns

[`ZipArrayType`](../wiki/TypeAlias.ZipArrayType)\<`T`\>

New array with combined elements from each input array

## Example

```ts
zip([1, 2], ['a', 'b']); // [[1, 'a'], [2, 'b']]
zip([1, 2, 3], ['a', 'b']); // [[1, 'a'], [2, 'b']]
```
