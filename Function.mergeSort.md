[umt](../wiki/globals) / mergeSort

# Function: mergeSort()

> **mergeSort**\<`T`\>(`array`, `compareFunction?`): `T`[]

Defined in: [Array/mergeSort.ts:12](https://github.com/riya-amemiya/UMT/blob/21b10ee2835c9221a877bd4df7f93a8a14e33fd3/package/main/src/Array/mergeSort.ts#L12)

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
