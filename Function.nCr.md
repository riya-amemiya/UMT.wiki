[umt](../wiki/globals) / nCr

# Function: nCr()

> **nCr**(`n`, `r`): `number`

Defined in: [Math/nCr.ts:14](https://github.com/riya-amemiya/UMT/blob/c627a45427da8ad16be376734568dd60b1c502ca/package/main/src/Math/nCr.ts#L14)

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

Number of combinations, Infinity when the result exceeds Number.MAX_VALUE, or NaN for invalid arguments

## Examples

```ts
nCr(5, 2); // 10
```

```ts
nCr(1000, 500); // 2.7028824094543666e+299
```

## Description

Calculates the number of ways to choose r items from a set of n items,
where the order doesn't matter. Uses the multiplicative formula
nCr = (n - k + 1) / 1 * (n - k + 2) / 2 * ... * n / k with k = min(r, n - r),
so the result stays finite whenever it fits in a double.
