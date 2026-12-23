[umt](../wiki/globals) / quickSortSimple

# Function: quickSortSimple()

> **quickSortSimple**\<`T`\>(`array`, `compareFunction?`, `startID?`, `endID?`): `T`[]

Defined in: [Simple/Array/quickSortSimple.ts:15](https://github.com/riya-amemiya/UMT/blob/12f66a66ea662a2ae6f6898829e02103b5bd3223/package/main/src/Simple/Array/quickSortSimple.ts#L15)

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
