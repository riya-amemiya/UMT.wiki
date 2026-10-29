[umt](../wiki/globals) / mergeSort

# Function: mergeSort()

> **mergeSort**\<`T`\>(`array`, `compareFunction?`): `T`[]

Defined in: [Array/mergeSort.ts:12](https://github.com/riya-amemiya/UMT/blob/cb8f66cd65eec3e907d2e1df26a79a76ed9c5e5b/package/main/src/Array/mergeSort.ts#L12)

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
