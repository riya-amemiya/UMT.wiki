[umt](../wiki/globals) / randomFloat

# Function: randomFloat()

> **randomFloat**(`min`, `max`): `number`

Defined in: [Random/randomFloat.ts:9](https://github.com/riya-amemiya/UMT/blob/c3647caa8434cf83f7679e81e83af0acd822f136/package/main/src/Random/randomFloat.ts#L9)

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
