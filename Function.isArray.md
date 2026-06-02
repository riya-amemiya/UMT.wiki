[umt](../wiki/globals) / isArray

# Function: isArray()

> **isArray**\<`T`\>(`array`): `array is T[]`

Defined in: [Validate/isArray.ts:8](https://github.com/riya-amemiya/UMT/blob/8686c5a1a53d988070334ac68f22bc5344cc437e/package/main/src/Validate/isArray.ts#L8)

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
