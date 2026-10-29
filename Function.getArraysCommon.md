[umt](../wiki/globals) / getArraysCommon

# Function: getArraysCommon()

> **getArraysCommon**\<`O`, `T`\>(`array`, ...`arrays`): `O`

Defined in: [Array/getArraysCommon.ts:8](https://github.com/riya-amemiya/UMT/blob/cb8f66cd65eec3e907d2e1df26a79a76ed9c5e5b/package/main/src/Array/getArraysCommon.ts#L8)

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
