[umt](../wiki/globals) / primeFactorization

# Function: primeFactorization()

> **primeFactorization**(`x`): `object`[]

Defined in: [Math/primeFactorization.ts:10](https://github.com/riya-amemiya/UMT/blob/ea892470a83295d002587c5903d11fb4e5eddbcb/package/main/src/Math/primeFactorization.ts#L10)

Performs prime factorization of a number

## Parameters

### x

`number`

Number to factorize

## Returns

`object`[]

Array of prime factors and their counts

## Example

```ts
primeFactorization(12); // [{number: 2, count: 2}, {number: 3, count: 1}]
```

## Description

Returns an array of objects containing prime factors and their counts.
For example, 12 = 2^2 * 3^1 is represented as [{number: 2, count: 2}, {number: 3, count: 1}]
