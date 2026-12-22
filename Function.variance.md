[umt](../wiki/globals) / variance

# Function: variance()

> **variance**(`values`, `sample?`): `number`

Defined in: [Math/variance.ts:19](https://github.com/riya-amemiya/UMT/blob/9fd97def257a61ae244a6e1c885ed12a538e135e/package/main/src/Math/variance.ts#L19)

Calculates the variance of a set of values

## Parameters

### values

`number`[]

Array of numeric values

### sample?

`boolean` = `false`

If true, divides by n - 1 (sample variance) instead of n (population variance)

## Returns

`number`

The variance, 0 for an empty array, or NaN for a sample of a single value

## Examples

```ts
variance([1, 2, 3]); // 0.6666666666666666
```

```ts
variance([1, 2, 3], true); // 1
```

```ts
variance([10, 12, 23, 23, 16, 23, 21, 16]); // 24
```
