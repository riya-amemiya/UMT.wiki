[umt](../wiki/globals) / randomFloat

# Function: randomFloat()

> **randomFloat**(`min`, `max`): `number`

Defined in: [Random/randomFloat.ts:9](https://github.com/riya-amemiya/UMT/blob/82ddca37cdb414a012c30f28c7b94672a7262ffc/package/main/src/Random/randomFloat.ts#L9)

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
