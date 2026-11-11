[umt](../wiki/globals) / isValueNaN

# Function: isValueNaN()

> **isValueNaN**(`value`, `loose?`): `boolean`

Defined in: [Validate/isValueNaN.ts:12](https://github.com/riya-amemiya/UMT/blob/7dd0f27b46e9c5676e531de5087fef6336f78002/package/main/src/Validate/isValueNaN.ts#L12)

Determines if a value is NaN

## Parameters

### value

`unknown`

Value to check

### loose?

`boolean` = `false`

If true, includes string values in NaN check (default: false)

## Returns

`boolean`

boolean - True if the value is NaN, false otherwise

## Example

```ts
isValueNaN(1); // false
isValueNaN("NaN"); // false
isValueNaN("NaN", true); // true
isValueNaN(parseInt("not a number")); // true
```
