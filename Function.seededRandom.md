[umt](../wiki/globals) / seededRandom

# Function: seededRandom()

> **seededRandom**(`seed`): () => `number`

Defined in: [Random/seededRandom.ts:24](https://github.com/riya-amemiya/UMT/blob/5a13243fb1713e28b3a9965733eedb272e2d5a5e/package/main/src/Random/seededRandom.ts#L24)

Returns a deterministic PRNG seeded from a number or string. Each call
produces a float in `[0, 1)` from the same xoshiro256** stream.

## Parameters

### seed

`string` \| `number`

Seed value

## Returns

A function that returns sequential pseudo-random floats

() => `number`

## Example

```ts
const rand = seededRandom("hello");
rand(); // deterministic for the same seed
```
