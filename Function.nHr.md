[umt](../wiki/globals) / nHr

# Function: nHr()

> **nHr**(`n`, `r`): `number`

Defined in: [Math/nHr.ts:13](https://github.com/riya-amemiya/UMT/blob/f8dfe51541b18e339dfbb6838b1922a8ae5f4d3b/package/main/src/Math/nHr.ts#L13)

Calculates combinations with repetition (nHr) - ways to choose r items from n items with repetition allowed

## Parameters

### n

`number`

Total number of items

### r

`number`

Number of items to choose

## Returns

`number`

Number of combinations with repetition, or NaN for invalid arguments

## Example

```ts
nHr(5, 2); // 15
```

## Description

Also known as "stars and bars" problem or "multichoose".
Uses the formula nHr = (n+r-1)Cr
