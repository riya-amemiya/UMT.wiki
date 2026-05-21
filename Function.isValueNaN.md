[umt](../wiki/globals) / isValueNaN

# Function: isValueNaN()

> **isValueNaN**(`value`, `loose?`): `boolean`

Defined in: [Validate/isValueNaN.ts:12](https://github.com/riya-amemiya/UMT/blob/14187c18b1075ef54d569c854a836376d3d07c82/package/main/src/Validate/isValueNaN.ts#L12)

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
