[umt](../wiki/globals) / getArraysCommon

# Function: getArraysCommon()

> **getArraysCommon**\<`O`, `T`\>(`array`, ...`arrays`): `O`

Defined in: [Array/getArraysCommon.ts:10](https://github.com/riya-amemiya/UMT/blob/36d3ceeaa57fdc61e4dc483db871e6f49fe6ce24/package/main/src/Array/getArraysCommon.ts#L10)

Extract common elements from multiple arrays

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

Array containing common elements

## Example

```ts
getArraysCommon([1, 2, 3], [2, 3, 4], [2, 5, 3]); // [2, 3]
```
