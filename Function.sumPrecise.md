[umt](../wiki/globals) / sumPrecise

# Function: sumPrecise()

> **sumPrecise**(`numbers`): `number`

Defined in: [Math/sumPrecise.ts:14](https://github.com/riya-amemiya/UMT/blob/8a1470d567fdc1ee5defe93cb083b52fdce907df/package/main/src/Math/sumPrecise.ts#L14)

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
