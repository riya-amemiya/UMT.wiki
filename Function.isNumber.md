[umt](../wiki/globals) / isNumber

# Function: isNumber()

> **isNumber**\<`T`\>(`number`, `loose?`): number is T extends true ? string \| number : number

Defined in: [Validate/isNumber.ts:10](https://github.com/riya-amemiya/UMT/blob/b28d35480d3ac8e3e5904292999b8db056b366de/package/main/src/Validate/isNumber.ts#L10)

Determines if the value represents a number

## Type Parameters

### T

`T` *extends* `boolean`

## Parameters

### number

`unknown`

Value to check

### loose?

`T` = `...`

Whether to include string representations of numbers (default: true)

## Returns

number is T extends true ? string \| number : number

boolean - True if the value represents a number, false otherwise

## Example

```ts
isNumber(0.1); // true
isNumber("0.1"); // true
isNumber("0.1", false); // false
```
