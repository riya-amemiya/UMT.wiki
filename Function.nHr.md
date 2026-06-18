[umt](../wiki/globals) / nHr

# Function: nHr()

> **nHr**(`n`, `r`): `number`

Defined in: [Math/nHr.ts:13](https://github.com/riya-amemiya/UMT/blob/57cf8ae0a9746b1dc15ce08952efdc377c86abd8/package/main/src/Math/nHr.ts#L13)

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
