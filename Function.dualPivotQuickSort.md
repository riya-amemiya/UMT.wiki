[umt](../wiki/globals) / dualPivotQuickSort

# Function: dualPivotQuickSort()

> **dualPivotQuickSort**\<`T`\>(`array`, `compareFunction?`, `startIndex?`, `endIndex?`, `insertionSortThreshold?`): `T`[]

Defined in: [Array/dualPivotQuickSort.ts:223](https://github.com/riya-amemiya/UMT/blob/0eac3d1b40a96b7894a5cf294645cfc734c8a2e8/package/main/src/Array/dualPivotQuickSort.ts#L223)

Sort array using dual-pivot quicksort algorithm
More efficient than traditional quicksort for arrays with many duplicate values

## Type Parameters

### T

`T`

## Parameters

### array

`T`[]

Array to be sorted

### compareFunction?

`CompareFunction`\<`T`\> = `...`

Optional comparison function

### startIndex?

`number` = `0`

Optional starting index (default: 0)

### endIndex?

`number` = `...`

Optional ending index (default: array.length - 1)

### insertionSortThreshold?

`number` = `10`

Optional threshold for insertion sort (default: 10)

## Returns

`T`[]

Sorted array

## Example

```ts
dualPivotQuickSort([3, 1, 4, 1, 5, 9, 2, 6, 5, 3]); // [1, 1, 2, 3, 3, 4, 5, 5, 6, 9]
dualPivotQuickSort(['banana', 'apple', 'orange']); // ['apple', 'banana', 'orange']
```
