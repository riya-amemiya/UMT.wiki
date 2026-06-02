[umt](../wiki/globals) / nCr

# Function: nCr()

> **nCr**(`n`, `r`): `number`

Defined in: [Math/nCr.ts:14](https://github.com/riya-amemiya/UMT/blob/684ca88f8d24e169f1e360c24a3c3e9734b6d88f/package/main/src/Math/nCr.ts#L14)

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
