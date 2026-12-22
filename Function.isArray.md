[umt](../wiki/globals) / isArray

# Function: isArray()

> **isArray**\<`T`\>(`array`): `array is T[]`

Defined in: [Validate/isArray.ts:8](https://github.com/riya-amemiya/UMT/blob/9e8b6838542f4852278faff0b6b881cfca56a5a0/package/main/src/Validate/isArray.ts#L8)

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
