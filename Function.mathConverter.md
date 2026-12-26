[umt](../wiki/globals) / mathConverter

# Function: mathConverter()

> **mathConverter**(`equation`): `string`

Defined in: [Math/mathConverter.ts:29](https://github.com/riya-amemiya/UMT/blob/f150f1944cbb36a1d3715d115114023c64a2bb22/package/main/src/Math/mathConverter.ts#L29)

Expands square of n into a sum of simpler multiplications

## Parameters

### equation

`string`

Mathematical expression to convert

## Returns

`string`

Converted expression

## Examples

```ts
mathConverter("1250*1250"); // "1500*1000+400*100+200*100+50*50"
```

```ts
mathConverter("1+12^2"); // "1+14*10+2*2"
```

```ts
mathConverter("10^3"); // "10^3"
```

## Description

This function converts expressions like n^2 or n*n into a sum of simpler multiplications
using the distributive property. For example, 1250² is converted to
(1000 + 200 + 50)² = 1500*1000 + 400*100 + 200*100 + 50*50.

Only the first product or power of two numbers is converted. The expression is
returned unchanged if that is not a square, or if the square is subtracted or is an
operand of "*", "/" or "^", where a sum would change the value.
