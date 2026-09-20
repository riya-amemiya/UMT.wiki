[umt](../wiki/globals) / getArraysDiff

# Function: getArraysDiff()

> **getArraysDiff**\<`O`, `T`\>(`array`, ...`arrays`): `O`

Defined in: [Array/getArraysDiff.ts:8](https://github.com/riya-amemiya/UMT/blob/31aa620280fdf5ef575f659a1d2e6faa8d3cc914/package/main/src/Array/getArraysDiff.ts#L8)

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
