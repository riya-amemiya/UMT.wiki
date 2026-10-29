[umt](../wiki/globals) / randomSelect

# Function: randomSelect()

> **randomSelect**\<`T`\>(`array`, `count`, `allowDuplicates?`): `T`[]

Defined in: [Array/randomSelect.ts:11](https://github.com/riya-amemiya/UMT/blob/cb8f66cd65eec3e907d2e1df26a79a76ed9c5e5b/package/main/src/Array/randomSelect.ts#L11)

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
