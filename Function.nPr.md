[umt](../wiki/globals) / nPr

# Function: nPr()

> **nPr**(`n`, `r`): `number`

Defined in: [Math/nPr.ts:11](https://github.com/riya-amemiya/UMT/blob/c3647caa8434cf83f7679e81e83af0acd822f136/package/main/src/Math/nPr.ts#L11)

Calculates permutations (nPr) - number of ways to arrange r items from n items

## Parameters

### n

`number`

Total number of items

### r

`number`

Number of items to arrange

## Returns

`number`

Number of permutations, or NaN for invalid arguments

## Example

```ts
nPr(5, 2); // 20
```

## Description

Calculates permutations where order matters, using the formula:
nPr = n * (n-1) * (n-2) * ... * (n-r+1)
