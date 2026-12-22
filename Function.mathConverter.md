[umt](../wiki/globals) / mathConverter

# Function: mathConverter()

> **mathConverter**(`equation`): `string`

Defined in: [Math/mathConverter.ts:13](https://github.com/riya-amemiya/UMT/blob/d201eba5c46c36138d1b69b7289df84fd22e8806/package/main/src/Math/mathConverter.ts#L13)

Expands square of n into a sum of simpler multiplications

## Parameters

### equation

`string`

Mathematical expression to convert

## Returns

`string`

Converted expression

## Example

```ts
mathConverter("1250*1250"); // "1500*1000+400*100+200*100+50*50"
```

## Description

This function converts expressions like n^2 or n*n into a sum of simpler multiplications
using the distributive property. For example, 1250² is converted to
(1000 + 200 + 50)² = 1500*1000 + 400*100 + 200*100 + 50*50.
