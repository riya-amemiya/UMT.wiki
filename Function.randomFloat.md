[umt](../wiki/globals) / randomFloat

# Function: randomFloat()

> **randomFloat**(`min`, `max`): `number`

Defined in: [Random/randomFloat.ts:19](https://github.com/riya-amemiya/UMT/blob/12350fb7e2fc20398d8e22256a4348bb0d73a328/package/main/src/Random/randomFloat.ts#L19)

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
