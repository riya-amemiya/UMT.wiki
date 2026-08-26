[umt](../wiki/globals) / getArraysCommon

# Function: getArraysCommon()

> **getArraysCommon**\<`O`, `T`\>(`array`, ...`arrays`): `O`

Defined in: [Array/getArraysCommon.ts:8](https://github.com/riya-amemiya/UMT/blob/4c1cad56a6078986aa292281dff4c4b0b729faa8/package/main/src/Array/getArraysCommon.ts#L8)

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
