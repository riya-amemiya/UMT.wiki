[umt](../wiki/globals) / randomFloat

# Function: randomFloat()

> **randomFloat**(`min`, `max`): `number`

Defined in: [Random/randomFloat.ts:19](https://github.com/riya-amemiya/UMT/blob/12f66a66ea662a2ae6f6898829e02103b5bd3223/package/main/src/Random/randomFloat.ts#L19)

Returns a random float in the half-open interval `[min, max)`.

## Parameters

### min

`number`

Inclusive lower bound

### max

`number`

Exclusive upper bound

## Returns

`number`

Random float

## Example

```ts
randomFloat(0, 1); // 0.000... up to but not including 1
```
