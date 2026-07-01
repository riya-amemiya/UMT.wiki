[umt](../wiki/globals) / timSort

# Function: timSort()

> **timSort**\<`T`\>(`array`, `compareFunction?`, `start?`, `end?`): `T`[]

Defined in: [Array/timSort.ts:88](https://github.com/riya-amemiya/UMT/blob/91f9a550dc40cf5658548d118bce2a6c4e22857d/package/main/src/Array/timSort.ts#L88)

Implementation of the TimSort algorithm, which combines the best features of
insertion sort and merge sort. It provides a stable sort with O(n log n)
worst-case time complexity.

## Type Parameters

### T

`T`

## Parameters

### array

`T`[]

Array to sort

### compareFunction?

`CompareFunction`\<`T`\> = `...`

Function to compare elements

### start?

`number` = `0`

Starting index for the sort range

### end?

`number` = `...`

Ending index for the sort range

## Returns

`T`[]

Sorted array

## Example

```ts
timSort([3, 1, 4, 1, 5]); // [1, 1, 3, 4, 5]
timSort(['b', 'a', 'c']); // ['a', 'b', 'c']
```
