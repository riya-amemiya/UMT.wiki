[umt](../wiki/globals) / standardDeviation

# Function: standardDeviation()

> **standardDeviation**(`values`): `number`

Defined in: [Math/standardDeviation.ts:19](https://github.com/riya-amemiya/UMT/blob/57cf8ae0a9746b1dc15ce08952efdc377c86abd8/package/main/src/Math/standardDeviation.ts#L19)

Calculates the standard deviation of a set of values

## Parameters

### values

`number`[]

Array of numeric values

## Returns

`number`

The standard deviation

## Examples

```ts
standardDeviation([1, 2, 3]); // 0.816496580927726
```

```ts
standardDeviation([10, 12, 23, 23, 16, 23, 21, 16]); // 4.898979485566356
```

## Description

The standard deviation is a measure of the amount of variation or dispersion of a set of values.
A low standard deviation indicates that the values tend to be close to the mean,
while a high standard deviation indicates that the values are spread out over a wider range.
