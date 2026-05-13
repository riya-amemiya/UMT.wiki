[umt](../wiki/globals) / solveEquation

# Function: solveEquation()

> **solveEquation**(`coefficients`, `constants`): `number`[]

Defined in: [Math/solveEquation.ts:23](https://github.com/riya-amemiya/UMT/blob/21b10ee2835c9221a877bd4df7f93a8a14e33fd3/package/main/src/Math/solveEquation.ts#L23)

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
