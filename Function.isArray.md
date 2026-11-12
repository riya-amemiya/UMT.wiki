[umt](../wiki/globals) / isArray

# Function: isArray()

> **isArray**\<`T`\>(`array`): `array is T[]`

Defined in: [Validate/isArray.ts:8](https://github.com/riya-amemiya/UMT/blob/8e280225c278e4362e398371881a4664d4bdac06/package/main/src/Validate/isArray.ts#L8)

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
