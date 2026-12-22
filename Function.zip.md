[umt](../wiki/globals) / zip

# Function: zip()

> **zip**\<`T`\>(...`arrays`): [`ZipArrayType`](../wiki/TypeAlias.ZipArrayType)\<`T`\>

Defined in: [Array/zip.ts:11](https://github.com/riya-amemiya/UMT/blob/9373add8dada5d5cfd8ecb7eadc789a24f8a5817/package/main/src/Array/zip.ts#L11)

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
