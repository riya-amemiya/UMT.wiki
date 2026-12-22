[umt](../wiki/globals) / dualPivotQuickSort

# Function: dualPivotQuickSort()

> **dualPivotQuickSort**\<`T`\>(`array`, `compareFunction?`, `startIndex?`, `endIndex?`, `insertionSortThreshold?`): `T`[]

Defined in: [Array/dualPivotQuickSort.ts:275](https://github.com/riya-amemiya/UMT/blob/e7a85fdc1edefe8dcaa7933c2bdbfa078a783bd1/package/main/src/Array/dualPivotQuickSort.ts#L275)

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
