[umt](../wiki/globals) / quantile

# Function: quantile()

> **quantile**(`values`, `q`): `number`

Defined in: [Math/quantile.ts:13](https://github.com/riya-amemiya/UMT/blob/b7d073898fe861eda1ade4355b64e9df7a4cce76/package/main/src/Math/quantile.ts#L13)

Calculates the q-th quantile of values in an array using linear interpolation

## Parameters

### values

`number`[]

Array of numbers

### q

`number`

Quantile (0-1), equivalent to percentile(values, q * 100)

## Returns

`number`

The quantile value, or NaN for an empty array

## Examples

```ts
quantile([1, 2, 3, 4, 5], 0.5); // 3
```

```ts
quantile([1, 2, 3, 4, 5], 0.25); // 2
```

```ts
quantile([1, 2, 3, 4], 0.5); // 2.5
```
