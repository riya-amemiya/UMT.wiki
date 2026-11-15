[umt](../wiki/globals) / variance

# Function: variance()

> **variance**(`values`, `sample?`): `number`

Defined in: [Math/variance.ts:17](https://github.com/riya-amemiya/UMT/blob/7a5a6fd8719c995518f934fb55a9934e109cebb1/package/main/src/Math/variance.ts#L17)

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
