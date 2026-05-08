[umt](../wiki/globals) / linearCongruentialGenerator

# Function: linearCongruentialGenerator()

> **linearCongruentialGenerator**(`seed`, `max?`, `multiplier?`, `increment?`): `number`

Defined in: [Math/linearCongruentialGenerator.ts:11](https://github.com/riya-amemiya/UMT/blob/c60cf6f091de5e4ff30b27e2dcc78e55cd4a2052/package/main/src/Math/linearCongruentialGenerator.ts#L11)

Linear Congruential Generator for random number generation

## Parameters

### seed

`number`

Initial seed value

### max?

`number` = `4_294_967_296`

Maximum value (default: 4294967296)

### multiplier?

`number` = `1_664_525`

Multiplier parameter (default: 1664525)

### increment?

`number` = `1_013_904_223`

Increment parameter (default: 1013904223)

## Returns

`number`

Random number generator function

## Example

```ts
const lcg = linearCongruentialGenerator(12345);
```
