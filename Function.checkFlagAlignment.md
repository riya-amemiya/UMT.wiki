[umt](../wiki/globals) / checkFlagAlignment

# Function: checkFlagAlignment()

> **checkFlagAlignment**\<`T`\>(`matrix`): `boolean`

Defined in: [Array/checkFlagAlignment.ts:11](https://github.com/riya-amemiya/UMT/blob/4c1cad56a6078986aa292281dff4c4b0b729faa8/package/main/src/Array/checkFlagAlignment.ts#L11)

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
