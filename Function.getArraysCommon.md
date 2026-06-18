[umt](../wiki/globals) / getArraysCommon

# Function: getArraysCommon()

> **getArraysCommon**\<`O`, `T`\>(`array`, ...`arrays`): `O`

Defined in: [Array/getArraysCommon.ts:8](https://github.com/riya-amemiya/UMT/blob/57cf8ae0a9746b1dc15ce08952efdc377c86abd8/package/main/src/Array/getArraysCommon.ts#L8)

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
