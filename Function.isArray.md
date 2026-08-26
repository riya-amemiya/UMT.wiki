[umt](../wiki/globals) / isArray

# Function: isArray()

> **isArray**\<`T`\>(`array`): `array is T[]`

Defined in: [Validate/isArray.ts:8](https://github.com/riya-amemiya/UMT/blob/4c1cad56a6078986aa292281dff4c4b0b729faa8/package/main/src/Validate/isArray.ts#L8)

Determines if the value is an array

## Type Parameters

### T

`T`

## Parameters

### array

`unknown`

Value to check

## Returns

`array is T[]`

boolean - True if the value is an array, false otherwise

## Example

```ts
isArray([1, 2, 3]); // true
isArray({}); // false
```
