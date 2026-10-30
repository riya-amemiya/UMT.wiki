[umt](../wiki/globals) / solveEquation

# Function: solveEquation()

> **solveEquation**(`coefficients`, `constants`): `number`[]

Defined in: [Math/solveEquation.ts:23](https://github.com/riya-amemiya/UMT/blob/f8dfe51541b18e339dfbb6838b1922a8ae5f4d3b/package/main/src/Math/solveEquation.ts#L23)

Solves a system of linear equations using Gaussian elimination

## Parameters

### coefficients

`number`[][]

Matrix of coefficients

### constants

`number`[]

Vector of constants

## Returns

`number`[]

Solution vector

## Example

```ts
// Solves the system:
// x + y = 4
// x + 2y = 10
solveEquation([
  [1, 1],
  [1, 2]
], [4, 10]); // returns [-2, 6]
```

## Description

Uses Gaussian elimination with partial pivoting to solve a system of linear equations.
The solution is rounded to 1 decimal place.
