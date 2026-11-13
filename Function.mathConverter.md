[umt](../wiki/globals) / mathConverter

# Function: mathConverter()

> **mathConverter**(`equation`): `string`

Defined in: [Math/mathConverter.ts:15](https://github.com/riya-amemiya/UMT/blob/5a488e8a789a2158af86bc5d93cbf0d91798653f/package/main/src/Math/mathConverter.ts#L15)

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
An expansion that reproduces its own input, such as "5*5+0*0" for "5*5",
is returned after the first repetition instead of being expanded forever.
