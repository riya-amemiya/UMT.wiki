[umt](../wiki/globals) / random

# Function: random()

> **random**(`max`, `min?`): `number`

Defined in: [Math/random.ts:9](https://github.com/riya-amemiya/UMT/blob/549887e7f86a3ca4e78f2f8332e9abcfa790f369/package/main/src/Math/random.ts#L9)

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
