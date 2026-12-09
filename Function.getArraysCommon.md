[umt](../wiki/globals) / getArraysCommon

# Function: getArraysCommon()

> **getArraysCommon**\<`O`, `T`\>(`array`, ...`arrays`): `O`

Defined in: [Array/getArraysCommon.ts:10](https://github.com/riya-amemiya/UMT/blob/73fecef22d2d2625026cc19f857764610ffc138a/package/main/src/Array/getArraysCommon.ts#L10)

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
