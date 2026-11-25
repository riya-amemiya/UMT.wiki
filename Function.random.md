[umt](../wiki/globals) / random

# Function: random()

> **random**(`max`, `min?`): `number`

Defined in: [Math/random.ts:9](https://github.com/riya-amemiya/UMT/blob/51f2f1be91e99b03d1ae85d613756a5847e7fafb/package/main/src/Math/random.ts#L9)

Generates a random integer between min and max (inclusive)

## Parameters

### max

`number`

Maximum value (inclusive)

### min?

`number` = `0`

Minimum value (inclusive, default: 0)

## Returns

`number`

Random integer between min and max

## Examples

```ts
random(10); // returns number between 0 and 10
```

```ts
random(10, 5); // returns number between 5 and 10
```
