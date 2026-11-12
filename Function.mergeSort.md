[umt](../wiki/globals) / mergeSort

# Function: mergeSort()

> **mergeSort**\<`T`\>(`array`, `compareFunction?`): `T`[]

Defined in: [Array/mergeSort.ts:12](https://github.com/riya-amemiya/UMT/blob/1b431e1b20ae8ed229233aa2d32f7fd5f67413fe/package/main/src/Array/mergeSort.ts#L12)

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
