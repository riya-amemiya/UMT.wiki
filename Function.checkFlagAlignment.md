[umt](../wiki/globals) / checkFlagAlignment

# Function: checkFlagAlignment()

> **checkFlagAlignment**\<`T`\>(`matrix`): `boolean`

Defined in: [Array/checkFlagAlignment.ts:11](https://github.com/riya-amemiya/UMT/blob/f8dfe51541b18e339dfbb6838b1922a8ae5f4d3b/package/main/src/Array/checkFlagAlignment.ts#L11)

Check if flags are aligned in any direction (horizontal, vertical, or diagonal)

## Type Parameters

### T

`T` *extends* `object`

## Parameters

### matrix

`T`[][]

Two-dimensional array of cells containing flags

## Returns

`boolean`

True if flags are aligned in any direction, false otherwise

## Example

```ts
checkFlagAlignment([
 [{ value: 1, flag: true }, { value: 2, flag: false }, { value: 3, flag: true }],
 [{ value: 4, flag: false }, { value: 5, flag: true }, { value: 6, flag: false }],
 [{ value: 7, flag: false }, { value: 8, flag: true }, { value: 9, flag: true }],
]); // true
```
