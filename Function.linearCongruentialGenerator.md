[umt](../wiki/globals) / linearCongruentialGenerator

# Function: linearCongruentialGenerator()

> **linearCongruentialGenerator**(`seed`, `max?`, `multiplier?`, `increment?`): `number`

Defined in: [Math/linearCongruentialGenerator.ts:11](https://github.com/riya-amemiya/UMT/blob/32d7a302f70218409a45b4e07eb17b8729670c17/package/main/src/Math/linearCongruentialGenerator.ts#L11)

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
