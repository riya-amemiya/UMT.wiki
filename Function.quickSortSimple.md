[umt](../wiki/globals) / quickSortSimple

# Function: quickSortSimple()

> **quickSortSimple**\<`T`\>(`array`, `compareFunction?`, `startID?`, `endID?`): `T`[]

Defined in: [Simple/Array/quickSortSimple.ts:15](https://github.com/riya-amemiya/UMT/blob/57cf8ae0a9746b1dc15ce08952efdc377c86abd8/package/main/src/Simple/Array/quickSortSimple.ts#L15)

Quick sort implementation for arrays

## Type Parameters

### T

`T`

Type of array elements

## Parameters

### array

`T`[]

Input array to sort

### compareFunction?

`CompareFunction`\<`T`\> = `...`

Function to determine sort order

### startID?

`number` = `0`

Starting index for sorting

### endID?

`number` = `...`

Ending index for sorting

## Returns

`T`[]

Sorted array

## Example

```ts
quickSort([1, 3, 2, 4, 5], (a, b) => a - b); // [1, 2, 3, 4, 5]
```
