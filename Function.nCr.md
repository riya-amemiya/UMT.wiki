[umt](../wiki/globals) / nCr

# Function: nCr()

> **nCr**(`n`, `r`): `number`

Defined in: [Math/nCr.ts:14](https://github.com/riya-amemiya/UMT/blob/bc2847a5aad08ba9722941817a02c5ade6f4ca9a/package/main/src/Math/nCr.ts#L14)

Calculates combinations (nCr) - number of ways to choose r items from n items

## Parameters

### n

`number`

Total number of items

### r

`number`

Number of items to choose

## Returns

`number`

Number of combinations, or NaN for invalid arguments

## Example

```ts
nCr(5, 2); // 10
```

## Description

Calculates the number of ways to choose r items from a set of n items,
where the order doesn't matter. Uses the formula nCr = nPr / r!
