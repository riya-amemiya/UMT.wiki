[umt](../wiki/globals) / zipLongest

# Function: zipLongest()

> **zipLongest**\<`T`\>(...`arrays`): [`ZipArrayType`](../wiki/TypeAlias.ZipArrayType)\<`T`\>

Defined in: [Array/zipLongest.ts:14](https://github.com/riya-amemiya/UMT/blob/c84172908b29d2771ffa667140b198476db79508/package/main/src/Array/zipLongest.ts#L14)

Combines arrays of different lengths by padding shorter arrays with undefined values
to match the length of the longest array

## Type Parameters

### T

`T` *extends* `unknown`[][]

## Parameters

### arrays

...`T`

List of arrays to combine

## Returns

[`ZipArrayType`](../wiki/TypeAlias.ZipArrayType)\<`T`\>

New array with combined elements from each input array,
                           padded with undefined values where necessary

## Example

```ts
zipLongest([1, 2], ['a']); // [[1, 'a'], [2, undefined]]
zipLongest([1], ['a', 'b']); // [[1, 'a'], [undefined, 'b']]
```
