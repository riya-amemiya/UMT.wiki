[umt](../wiki/globals) / getArraysDiff

# Function: getArraysDiff()

> **getArraysDiff**\<`O`, `T`\>(`array`, ...`arrays`): `O`

Defined in: [Array/getArraysDiff.ts:11](https://github.com/riya-amemiya/UMT/blob/e7a85fdc1edefe8dcaa7933c2bdbfa078a783bd1/package/main/src/Array/getArraysDiff.ts#L11)

Extract elements that are not common between arrays

## Type Parameters

### O

`O`

### T

`T` *extends* `unknown`[] = `unknown`[]

## Parameters

### array

`T`

The first array

### arrays

...`T`[]

Additional arrays to compare

## Returns

`O`

Distinct values contained in exactly one of the arrays, in order of first appearance.
Repeating a value inside one array makes no difference.

## Example

```ts
getArraysDiff([1, 2, 3], [2, 3, 4]); // [1, 4]
```
