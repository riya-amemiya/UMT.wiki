[umt](../wiki/globals) / standardDeviation

# Function: standardDeviation()

> **standardDeviation**(`values`, `sample?`): `number`

Defined in: [Math/standardDeviation.ts:16](https://github.com/riya-amemiya/UMT/blob/10470cc0be8fb7d1f286ac98295eb6c8bfa08229/package/main/src/Math/standardDeviation.ts#L16)

Calculates the standard deviation of a set of values

## Parameters

### values

`number`[]

Array of numeric values

### sample?

`boolean` = `false`

If true, uses the sample variance (n - 1) instead of the population variance (n)

## Returns

`number`

The standard deviation, 0 for an empty array, or NaN for a sample of a single value

## Examples

```ts
standardDeviation([1, 2, 3]); // 0.816496580927726
```

```ts
standardDeviation([1, 2, 3], true); // 1
```

```ts
standardDeviation([10, 12, 23, 23, 16, 23, 21, 16]); // 4.898979485566356
```

## Description

The standard deviation is a measure of the amount of variation or dispersion of a set of values.
A low standard deviation indicates that the values tend to be close to the mean,
while a high standard deviation indicates that the values are spread out over a wider range.
