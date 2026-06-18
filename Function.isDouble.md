[umt](../wiki/globals) / isDouble

# Function: isDouble()

> **isDouble**\<`T`\>(`x`, `loose?`): x is T extends true ? string \| number : number

Defined in: [Validate/isDouble.ts:11](https://github.com/riya-amemiya/UMT/blob/57cf8ae0a9746b1dc15ce08952efdc377c86abd8/package/main/src/Validate/isDouble.ts#L11)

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
