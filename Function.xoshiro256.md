[umt](../wiki/globals) / xoshiro256

# Function: xoshiro256()

> **xoshiro256**(`state`, `min?`, `max?`): `number`

Defined in: [Math/xoshiro256.ts:13](https://github.com/riya-amemiya/UMT/blob/b515086ce31c2138236c62e4601e455b29eeb8cb/package/main/src/Math/xoshiro256.ts#L13)

Generates random numbers using the Xoshiro256** algorithm

## Parameters

### state

\[`number`, `number`, `number`, `number`\]

Array of four 32-bit state values

### min?

`number` = `0`

Minimum value of the generated random number (inclusive)

### max?

`number` = `1`

Maximum value of the generated random number (exclusive)

## Returns

`number`

Generated random number between min and max

## Description

Xoshiro256** is a fast, high-quality pseudorandom number generator.
This implementation modifies the internal state array in place.
