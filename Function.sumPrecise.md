[umt](../wiki/globals) / sumPrecise

# Function: sumPrecise()

> **sumPrecise**(`numbers`): `number`

Defined in: [Math/sumPrecise.ts:14](https://github.com/riya-amemiya/UMT/blob/7bdb24984498750dbf71ae5d5b8be21cd4bd9035/package/main/src/Math/sumPrecise.ts#L14)

Computes the sum of an array of numbers using the Neumaier
summation algorithm for improved floating-point precision.

## Parameters

### numbers

`number`[]

The array of numbers to sum.

## Returns

`number`

The precise sum of all numbers.

## Example

```typescript
sumPrecise([0.1, 0.2, 0.3]);    // 0.6
sumPrecise([1e20, 1, -1e20]);    // 1
```
