[umt](../wiki/globals) / insertionSort

# Function: insertionSort()

> **insertionSort**\<`T`\>(`array`, `compareFunction?`, `start?`, `end?`): `T`[]

Defined in: [Array/insertionSort.ts:27](https://github.com/riya-amemiya/UMT/blob/99787b08684edb56b3cd520b447fe501aef41806/package/main/src/Array/insertionSort.ts#L27)

Sort an array using insertion sort algorithm

## Type Parameters

### T

`T`

## Parameters

### array

`T`[]

Array to sort

### compareFunction?

`CompareFunction`\<`T`\> = `...`

Function to compare two elements

### start?

`number` = `0`

Starting index for sorting (inclusive)

### end?

`number` = `...`

Ending index for sorting (inclusive)

## Returns

`T`[]

Sorted array

## Examples

```ts
const numbers = [4, 2, 7, 1, 3];
insertionSort(numbers); // [1, 2, 3, 4, 7]
```

```ts
const numbers = [4, 2, 7, 1, 3];
insertionSort(numbers, (a, b) => a - b); // [1, 2, 3, 4, 7]
```

```ts
const numbers = [4, 2, 7, 1, 3];
insertionSort(numbers, undefined, 1, 3); // [4, 1, 2, 7, 3]
```
