[umt](../wiki/globals) / getArraysDiff

# Function: getArraysDiff()

> **getArraysDiff**\<`O`, `T`\>(`array`, ...`arrays`): `O`

Defined in: [Array/getArraysDiff.ts:10](https://github.com/riya-amemiya/UMT/blob/4a98ccdef4484c71c0a6b49789e55da42f6146e5/package/main/src/Array/getArraysDiff.ts#L10)

Extract elements that are not common between arrays

## Type Parameters

### O

`O`

### T

`T` *extends* `unknown`[] = `unknown`[]

## Parameters

### array

`T`

The first array

### arrays

...`T`[]

Additional arrays to compare

## Returns

`O`

Array containing elements that appear only once across all arrays

## Example

```ts
getArraysDiff([1, 2, 3], [2, 3, 4]); // [1, 4]
```
