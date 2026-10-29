[umt](../wiki/globals) / quickSort

# Function: quickSort()

> **quickSort**\<`T`\>(`array`, `compareFunction?`, `startIndex?`, `endIndex?`, `insertionSortThreshold?`): `T`[]

Defined in: [Array/quickSort.ts:138](https://github.com/riya-amemiya/UMT/blob/e800ac69e81c59957e3c5bbf109d85bcb4a11544/package/main/src/Array/quickSort.ts#L138)

Sorts an array using a hybrid algorithm combining QuickSort and InsertionSort

## Type Parameters

### T

`T`

## Parameters

### array

`T`[]

Array to sort

### compareFunction?

`CompareFunction`\<`T`\> = `...`

Comparison function that returns negative if a < b, zero if a = b, positive if a > b

### startIndex?

`number` = `0`

Starting index for the sort range (default: 0)

### endIndex?

`number` = `...`

Ending index for the sort range (default: array.length - 1)

### insertionSortThreshold?

`number` = `10`

Threshold for switching to insertion sort (default: 10)

## Returns

`T`[]

Sorted array

## Example

```ts
quickSort([1, 3, 2, 4, 5]); // [1, 2, 3, 4, 5]
quickSort([1, 3, 2], (a, b) => b - a); // [3, 2, 1]
quickSort(['b', 'a', 'c']); // ['a', 'b', 'c']
```
