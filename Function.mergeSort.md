[umt](../wiki/globals) / mergeSort

# Function: mergeSort()

> **mergeSort**\<`T`\>(`array`, `compareFunction?`): `T`[]

Defined in: [Array/mergeSort.ts:12](https://github.com/riya-amemiya/UMT/blob/d3c359ad4882fe28fbfd77dd023794bb7a3f90bf/package/main/src/Array/mergeSort.ts#L12)

Merge sort implementation

## Type Parameters

### T

`T`

## Parameters

### array

`T`[]

Array to sort

### compareFunction?

`CompareFunction`\<`T`\> = `compareFunctionDefault`

Comparison function

## Returns

`T`[]

Sorted array

## Example

```ts
mergeSort([1, 3, 2, 4, 5], (a, b) => a - b); // [1, 2, 3, 4, 5]
```
