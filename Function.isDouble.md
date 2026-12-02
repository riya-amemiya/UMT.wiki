[umt](../wiki/globals) / isDouble

# Function: isDouble()

> **isDouble**\<`T`\>(`x`, `loose?`): x is T extends true ? string \| number : number

Defined in: [Validate/isDouble.ts:11](https://github.com/riya-amemiya/UMT/blob/5a13243fb1713e28b3a9965733eedb272e2d5a5e/package/main/src/Validate/isDouble.ts#L11)

Determines if the value is a decimal number

## Type Parameters

### T

`T` *extends* `boolean` = `true`

## Parameters

### x

`unknown`

Value to check

### loose?

`T` = `...`

Whether to include string representations of decimal numbers

## Returns

x is T extends true ? string \| number : number

boolean - True if the value is a decimal number, false otherwise

## Example

```ts
isDouble(0.1); // true
isDouble("0.1"); // true
isDouble("0.1", false); // false
```
