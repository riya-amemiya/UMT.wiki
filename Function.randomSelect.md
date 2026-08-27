[umt](../wiki/globals) / randomSelect

# Function: randomSelect()

> **randomSelect**\<`T`\>(`array`, `count`, `allowDuplicates?`): `T`[]

Defined in: [Array/randomSelect.ts:11](https://github.com/riya-amemiya/UMT/blob/49fa9dfa0388e069e314ec8f1cdaa023ef94cc3d/package/main/src/Array/randomSelect.ts#L11)

Randomly selects a specified number of elements from an array

## Type Parameters

### T

`T`

## Parameters

### array

`T`[]

Source array

### count

`number`

Number of elements to select

### allowDuplicates?

`boolean` = `false`

Whether to allow duplicate selections (default: false)

## Returns

`T`[]

Array of randomly selected elements

## Example

```ts
randomSelect([1, 2, 3, 4, 5], 2); // [3, 1]
```
